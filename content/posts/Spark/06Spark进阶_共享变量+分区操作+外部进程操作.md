---
title: "【Spark06】Spark 进阶：共享变量、分区操作与外部进程"
date: 2026-12-23T18:20:32+08:00
draft: false
tags: ["Spark", "RDD", "累加器", "广播变量", "分区操作", "外部进程"]
categories: ["Spark"]
description: "介绍 Spark 的累加器与广播变量，讲解 RDD 分区级算子的使用场景与原理，以及如何通过 pipe 调用外部进程处理数据。"
---

# 1、共享变量

## 1.1 引入：为什么 Spark 需要共享变量？

在集群模式下，Spark 会序列化传给 RDD 操作的函数及其捕获的变量，Executor 上的 Task 使用反序列化后的闭包执行。这就是 Spark 的**闭包序列化机制**。Task 修改的是自己的**本地变量副本**，不会回写 Driver 端的原始变量。

但是，有时候需要在多个任务之间共享变量，或者在任务(Task)和任务控制节点(Driver Program)之间共享变量。

Spark 的累加器（Accumulator）和广播变量（Broadcast Variable），就是 Spark 提供的两种特殊的**共享变量**机制。

理解它们之前，最重要的是先搞清楚一个问题：

### 普通程序中，变量可以直接共享

假设我们使用 Python 编写一个普通的单机程序：

```python
counter = 0

for number in [1, 2, 3, 4, 5]:
    if number % 2 == 0:
        counter += 1

print(counter)  # 2
```

这里的 `counter` 可以被循环中的代码直接修改，因为代码在同一个进程内执行。

但是 Spark 不一样。

### Spark 是分布式执行的

Spark 的 Driver 负责构建任务，Executor 负责执行任务。

例如：

```scala
val sc: SparkContext = spark.sparkContext

var counter = 0

val rdd = sc.parallelize(Seq(1, 2, 3, 4, 5), 2)

rdd.foreach { number =>
  if (number % 2 == 0) {
    counter += 1
  }
}

println(counter) // 通常输出 0，而不是 2
```

你可能希望输出 `2`，但实际 Driver 中的 `counter` 仍然是 `0`。

这是因为：

1. `counter` 最初定义在 Driver 进程中。

2. Spark 将任务需要的函数和变量序列化，发送给 Executor。

3. Executor 使用自己进程中的变量副本执行任务。

4. **Executor 修改的是自己的副本，不会自动修改 Driver 中的原始变量**。

> 💡 注意：本地模式（local）中，任务可能和 Driver 运行在同一个 JVM，使得某些写法**看起来可以修改 Driver 中的变量**（要在集群下运行才能测出来）

这就引出了两个需求：

- **累加器**：Executor 处理数据时，如何将统计信息汇总给 Driver？

- **广播变量**：Driver 如何高效地把一份大型只读数据提供给多个 Executor？

## 1.2 累加器

假设我们正在处理一个包含大量记录的 RDD，我们希望统计：

- 有多少条记录格式错误？

- 有多少条记录被过滤？

- 有多少条记录处理成功？

通过spark执行必然会出现多个Task，**累加器允许多个 Task 对同一个逻辑变量贡献增量**，Spark 再将这些增量汇总，使 Driver 能够读取最终结果。

```scala
val invalidCount = sc.longAccumulator("InvalidRecords") //累加器的定义
val data = Seq("100", "200", "abc", "300", "xyz")
val rdd = sc.parallelize(data, 2)

val result = rdd.flatMap { value =>
  val parsed =
    if (value.nonEmpty && value.forall(_.isDigit)) {
      try Some(value.toInt)
      catch {
        case _: NumberFormatException => None
      }
    } else {
      None
    }

  if (parsed.isEmpty) invalidCount.add(1L)
  parsed
}.collect()

println(result.toList)   // List(100, 200, 300)
println(invalidCount.value) // 2
```

这个例子只接受不带符号、且能解析为 `Int` 的数字字符串。像 `2147483648` 这样超出 `Int` 范围的字符串，也会计入无效记录，而不是让 Task 因解析失败而退出。

执行过程：

1. Driver 创建 `invalidCount`。

2. Spark 将任务分配到不同 Executor。

3. 每个 Task 遇到无效数据时，调用 `invalidCount.add(1L)`。

4. Task 完成后，Spark 将各 Task 的累加更新汇总到 Driver。

5. Driver 读取 `invalidCount.value`。

```mermaid
flowchart TD
    T1["<b>Task 1（分区 0）</b><br/>100、200 → 不更新"]
    T2["<b>Task 2（分区 1）</b><br/>abc、xyz → 各 add(1)"]
    D["<b>Driver</b><br/>累加器 = 2"]

    T1 --> D
    T2 --> D

    classDef driver fill:#d5f5e3,stroke:#27ae60,stroke-width:2px,color:#1e8449
    class D driver
    class T1,T2 task
```

> ⚠️ 注意：上述代码在 `flatMap`（Transformation）中更新累加器。示例用 `collect()` 读取所有数据，但仅调用一次 Action 并不保证上游不会重算。这种计数适合调试或监控，不适合作为正式业务结果。

### 1.2.1 累加器原理：三阶段聚合

| 阶段        | 发生位置       | 主要操作                                    |
| --------- | ---------- | --------------------------------------- |
| **初始化**​  | Driver     | 创建累加器并注册，分配唯一 ID，定义聚合逻辑（如加法）            |
| **局部聚合**​ | 各 Executor | 各 Task 反序列化得到独立的**零值副本**，在本地累加          |
| **全局合并**​ | Driver     | 任务完成后，Driver 将所有局部结果通过 `merge()` 合并为最终值 |

#### 初始化

在 Spark 中，可以使用 `SparkContext.longAccumulator()` 创建一个长整型累加器。

```scala
val invalidCount = sc.longAccumulator("InvalidRecords")
println(invalidCount.value) // 0
```

- `"InvalidRecords"` 是累加器的名称，方便在 Spark UI 中识别。

- 初始值为 `0L`。

- `invalidCount.value` 在 Driver 中读取当前累计值。

创建累加器时，Spark 内部会为它分配一个 ID用于唯一标识逻辑累加器`invalidCount`，并在 Driver 端进行注册。同一累加器的不同 Task 副本保留相同的逻辑 ID，以便 Driver 识别并合并。

累加器不仅保存一个数值，还需要知道如何进行更新和合并。所以初始化时还定义了聚合行为，并通过 `AccumulatorV2[IN, OUT]` 抽象定义这些操作。

| 方法               | 作用            |
| ---------------- | ------------- |
| `isZero`         | 判断当前是否为零值状态   |
| `copy()`         | 创建当前累加器的独立副本  |
| `reset()`        | 将累加器重置到零值状态   |
| `copyAndReset()` | 复制累加器并重置为零值   |
| `add(v)`         | 将输入值加入本地累加器   |
| `merge(other)`   | 合并另一个累加器的局部结果 |
| `value`          | 读取累加器当前结果     |

对于 `LongAccumulator`，这些操作可以简单理解为：

```
add(3L)       // 当前值增加 3
merge(other)  // 当前值加上 other 的值
value         // 返回当前累计值
```

其中 `copyAndReset()` 的默认实现逻辑大致如下：

```
def copyAndReset(): AccumulatorV2[IN, OUT] = {
  val copyAcc = copy()
  copyAcc.reset()
  copyAcc
}
```

Driver 在序列化累加器时调用 `copyAndReset()`，让 Task 拿到的副本拥有独立的状态，并从零值开始累加。

#### 局部聚合

累加器的更新**不会实时同步**回 Driver。Task 先在本地累加，完成后随任务结果上报局部更新，Driver 再根据任务状态决定是否合并。

如果所有 Task 都直接修改 Driver 中的同一个变量，就会面临两个问题：

- 跨进程访问成本：每次更新都需要跨网络通信。

- 并发更新问题：多个 Task 同时修改同一状态，需要同步协调。

通过本地副本，Spark 避免了这种逐条远程更新。

所以Task 在处理数据时执行：`invalidCount.add(1L)`时，它不会立即通过网络通知 Driver。

- Task 在本地累加器副本中更新数值。

- Task 执行结束时，Spark 收集该 Task 的累加器更新。

- 更新随任务完成信息返回调度端。

- Driver 根据任务状态和累加器 ID 处理更新。

除此之外，Executor 的心跳机制也可以携带任务指标的中间更新，供调度器和 Spark UI 使用。但必须区分两种信息：

| 更新类型           | 用途                     |
| -------------- | ---------------------- |
| Task 完成时的累加器更新 | 用于 Driver 对用户累加器进行正式合并 |
| 心跳携带的中间指标      | 主要用于任务监控和 Spark UI 展示  |

对于普通用户自定义累加器，不能把 Spark UI 上的中间指标更新等同于 Driver 代码中的 `counter.value` 已经更新。

Action 执行期间，`acc.value` 可能只包含已经合并的部分更新。要读取本次执行后的累计值，应等待 Action 成功完成。即便 Action 成功，Transformation 重算仍可能使计数偏大。

#### 全局合并

Driver 合并时依靠累加器对象之间的 `merge()`方法，由于Spark 的 Task 是并行执行的，完成顺序不确定，同时 Driver 接收局部结果的顺序也不一定固定。所以如果聚合操作依赖顺序，就可能导致同一批数据在不同运行中得到不同结果。

这要求聚合逻辑在数学上满足以下三条代数定律：

- **交换律**：`a.merge(b) ≡ b.merge(a)`

- **结合律**：`(a merge b) merge c ≡ a merge (b merge c)`

- **零值单位元**：`a merge zero == a`

不满足这些定律的操作（比如**求平均值**，因为 `(a+b)/2` 不满足结合律）**不能直接用作累加器**。

### 1.2.2 自定义累加器

下面使用 `AccumulatorV2` 实现一个同时统计总和与数量的累加器，进一步理解 `add()`、`copyAndReset()` 和 `merge()` 的关系。

```scala
import org.apache.spark.util.AccumulatorV2

class AverageAccumulator
  extends AccumulatorV2[Long, (Long, Long)] {

  private var sum = 0L
  private var count = 0L

  // 判断是否处于零值状态
  override def isZero: Boolean =
    sum == 0L && count == 0L

  // 创建独立副本
  override def copy(): AverageAccumulator = {
    val acc = new AverageAccumulator()
    acc.sum = this.sum
    acc.count = this.count
    acc
  }

  // 重置为零值
  override def reset(): Unit = {
    sum = 0L
    count = 0L
  }

  // Task 本地更新
  override def add(v: Long): Unit = {
    sum += v
    count += 1L
  }

  // Driver 合并局部结果
  override def merge(
      other: AccumulatorV2[Long, (Long, Long)]
  ): Unit = {
    val (otherSum, otherCount) = other.value
    sum += otherSum
    count += otherCount
  }

  // Driver 读取结果
  override def value: (Long, Long) =
    (sum, count)
}
```

使用方式：

```scala
val avgAcc = new AverageAccumulator()

sc.register(avgAcc, "AverageAccumulator")

val rdd = sc.parallelize(
  Seq(10L, 20L, 30L, 40L),
  2
)

rdd.foreach { x =>
  avgAcc.add(x)
}

val (sum, count) = avgAcc.value

val average = if (count == 0L) None else Some(sum.toDouble / count)

println(s"sum = $sum")
println(s"count = $count")
println(s"average = ${average.fold("无数据")(_.toString)}")
```

正常执行输出：

```
sum = 100
count = 4
average = 25.0
```

这里需要特别注意：

- `add()` 接收的是单条输入数据。

- `merge()` 接收的是另一个累加器的局部聚合状态。

- `copy()` 必须创建独立副本。如果内部包含可变集合，也需要正确复制这些集合，避免不同副本共享可变状态。

- 空输入没有平均值。示例用 `None` 表示无数据，避免直接用 `0.0 / 0` 得到 `NaN`。

- 这里自定义累加器是为了展示实现原理；Spark 内置的 `LongAccumulator` 已提供 `sum`、`count` 和 `avg`。真实业务中精确计算平均值，应该优先使用 RDD 的 `aggregate()` 或 DataFrame 的 `avg()`。

### 1.2.3 累加器特点

| 特点          | 说明                                     |
| ----------- | -------------------------------------- |
| 更新方向        | 主要是 Executor 向 Driver 单向汇总             |
| Executor    | 调用 `add()` 更新本地副本，不能通过 `value` 读取全局累计值 |
| Driver      | 读取 `value`；等待 Action 成功完成后再取本次执行后的累计值  |
| 典型用途        | 计数、统计、监控、调试（如脏数据计数）                    |
| 是否替代 RDD 计算 | 否，精确业务聚合请用 count()、reduce() 等          |

对于用户累加器，[Spark RDD 编程指南](https://spark.apache.org/docs/3.5.7/rdd-programming-guide.html#accumulators) 区分了两种情况：

- **直接在 Action 的任务函数中更新**（如 `rdd.foreach` 的函数体）：在同一个 Action 中，每个任务的更新只会被合并一次（exactly-once）。
- **在 Transformation 中更新**（如 `map` 的函数体）：即使由 `collect()` 等 Action 触发，更新次数也不保证，任务或 Stage 重跑时可能重复合并。

#### 为什么 Transformation 中累加器的值不确定？

**Spark 的惰性计算（Lazy Evaluation）** 意味着 Transformation 在定义时不会立即执行。Action 决定要计算哪些数据，但并不保证 Transformation 的代码正好执行一次。

举例：

`map` 是 Transformation，不会立即执行，只有被 Action（`count`、`collect`）触发才会计算

由于 `mapped` 没有被 `cache()`，两次 Action 都会重新执行从 `rdd` 开始的整个血缘链，导致 `map` 被执行两次，累加器加了两次。

```scala
val counter = sc.longAccumulator("Counter")
val rdd = sc.parallelize(Seq(1, 2, 3))
val mapped = rdd.map { x =>
  counter.add(1L)
  x
}
mapped.count()   // 触发一次计算，counter += 3
mapped.collect() // 由于未缓存，再次触发计算，counter += 3
println(counter.value) // 输出 6
```

除了多次 Action，缓存分区丢失或 Stage 重跑也可能触发重算，`cache()` 不能保证只算一次。反过来，`take(n)` 可能只遍历部分分区和记录，也不保证处理整个 RDD。

#### 累加器的容错核心

任务失败重试、推测执行或 Stage 重算时，同一个分区的代码可能执行多次。以 [Spark 3.5.7 的结果任务](https://github.com/apache/spark/blob/v3.5.7/core/src/main/scala/org/apache/spark/scheduler/DAGScheduler.scala#L1849) 为例，Driver 会检查该任务的输出是否已经接收，只在首次接收成功结果时合并其更新，而不是按任务尝试编号去重。

> Exactly-once 指累加器更新只合并一次，不代表任务代码只执行一次，也不保证任务中的外部写入等副作用只发生一次。

### 1.2.4 使用建议

- 统计处理过程中发生的事件（如错误记录数）：可以放在 Transformation 中，但需知晓可能被多次执行（适合近似统计或调试）。最好不通过累加器完成正式业务聚合
- 精确计数：优先使用 `filter().count()`、`reduce()` 或 DataFrame 聚合。
- 如果只需要监控一次 Action，且能把更新直接放在 `rdd.foreach` 的任务函数中，就优先这样做。重复运行 Action 会继续更新同一个累加器；要分开统计，可以为每次运行创建新的累加器。

## 1.3 广播变量

Spark 会[自动广播同一个 Stage 内多个 Task 共用的序列化数据](https://spark.apache.org/docs/3.5.7/rdd-programming-guide.html#broadcast-variables)，而不是为每个 Task 单独传输一份完整的闭包数据。不过，Task 执行前仍要反序列化这些数据；大对象如果被多个 Stage 捕获，也可能随不同 Stage 重复分发。

举个例子，假设我们有：

- 一个包含一亿条订单记录的 RDD，如`(1, 101)`。

- 一个包含十万个商品 ID 和商品分类的字典，如 `101 -> "Electronics"`。

我们希望在处理每条订单时，根据商品 ID 查找对应的商品分类，例如用 `101` 查到 `"Electronics"`。最直接的做法是把商品字典作为普通外部变量，在 `map()` 中使用。

```scala
// 商品分类的字典
val productDict = Map(
  101 -> "Electronics",
  102 -> "Books",
  103 -> "Clothing"
)
// 订单记录
val orders = sc.parallelize(
  Seq(
    (1, 101),
    (2, 103),
    (3, 102)
  )
)

val result = orders.map { case (orderId, productId) =>
  val category = productDict.get(productId)
  (orderId, productId, category)
}

result.collect().foreach(println)
```

字典小时，直接捕获通常就够了。如果 `productDict` 有数 MB，频繁反序列化就会带来开销；如果多个 Stage 都要使用这份字典，也值得显式广播以便复用。

### 1.3.1 使用广播变量

**广播变量**让 Task 复用大型只读数据。`sc.broadcast` 返回 `org.apache.spark.broadcast.Broadcast[T]` 句柄，Task 捕获这个句柄并通过 `.value` 按需访问数据。Spark 使用类似 BitTorrent 的机制分发数据。

```scala
// 商品分类的字典
val productDict = Map(
  101 -> "Electronics",
  102 -> "Books",
  103 -> "Clothing"
)

// Driver 根据字典创建广播变量
val broadcastDict = sc.broadcast(productDict) //关键代码
// 订单记录
val orders = sc.parallelize(
  Seq(
    (1, 101),
    (2, 103),
    (3, 102)
  ),
  2
)

val result = orders.map { case (orderId, productId) =>
  val category = broadcastDict.value.get(productId) //关键代码
  (orderId, productId, category)
}

result.collect().foreach(println)
```

这里的关键代码是：

```scala
val broadcastDict = sc.broadcast(productDict)
```

以及 Executor 端的：

```scala
broadcastDict.value
```

同一个广播变量可以跨 Stage 使用。同一 Executor 上的多个 Task 通常可以复用本地缓存的广播值；如果缓存被释放，后续访问可能需要重新获取，所以不保证每个 Executor 只接收一次。

广播值应视为只读：不要修改广播时传入的原对象，也不要修改 `.value` 返回的可变对象。同一个 Executor 上的 Task 可能共享本地缓存的对象，而这些修改不会同步到其他 Executor。

### 1.3.2 释放广播变量

当不再需要广播数据时，可以执行：

```
broadcastDict.unpersist()
```

释放 Executor 端缓存的广播数据；之后仍可按需重新获取。

如果确定后续不会再使用：

```
broadcastDict.destroy()
```

这会永久销毁该广播变量，使其不能继续使用。

# 2、基于分区的操作

Spark 基于分区的操作非常常用，是 Spark 性能调优的必备技能。

## 2.1 为什么需要基于分区的操作

回顾一下：普通的 `map`、`filter` 是**基于元素（element-wise）**的操作——对 RDD 中的**每一个元素**执行一次函数。

```scala
rdd.map(x => x * 2)  // 每个元素都会调用一次匿名函数
```

这在大多数情况下没问题，但遇到以下场景就会暴露出两个痛点：

- **频繁创建/销毁对象**：如果每次处理都要新建一个重量级对象（如数据库连接、HTTP 客户端），每条记录都要建一次连接、销毁一次连接，开销灾难性

- ​**无法批量处理**：有些操作天然需要攒一批数据再处理（如批量写 Kafka、批量写 JDBC）。一个 Partition 里的所有记录，是在**同一个 Task、同一个 JVM、同一批线程**里连续处理的。既然如此，完全可以让"初始化"这件事**每个分区只做一次**，然后这个分区内的所有记录复用同一个连接/对象。

基于分区的操作（`mapPartitions`、`foreachPartition` 等分区级算子）就是为了解决这些问题：**让函数只在每个分区上执行一次，而不是每个元素执行一次，把"每记录一次的开销"摊薄成"每分区一次"**。

## 2.2 常用分区算子

| 算子                         | 适用场景                 | 类型             | 作用                                               | 与 map/foreach 的区别 |
| -------------------------- | -------------------- | -------------- | ------------------------------------------------ | ----------------- |
| `mapPartitions`            | 分区级Transformation    | Transformation | 对每个分区应用一个函数，函数参数是 `Iterator[T]`，返回 `Iterator[U]` | 一个分区只调用一次函数       |
| `mapPartitionsWithIndex`   | 带分区编号的Transformation | Transformation | 同上，但额外提供分区索引                                     | 可知道数据来自哪个分区       |
| `foreachPartition`         | 分区级 Action（写库首选）     | Action         | 对每个分区应用一个函数，无返回值                                 | 常用于写外部存储          |
| `partitionBy`              | 自定义分区（PairRDD 专用）    | Transformation | 按指定的 Partitioner 重新分区                            | 用于自定义分区逻辑         |
| `repartition` / `coalesce` | 调整分区数量               | Transformation | 调整分区数量                                           | 改变并行度             |

> 💡 注意：`mapPartitions` 是**惰性**的（Transformation），`foreachPartition` 是**立即执行**的（Action）。

## 2.3 使用

### mapPartitions

**签名**：`mapPartitions(iter: Iterator[T] => Iterator[U])`

**核心用途**：分区内**复用昂贵资源**（数据库连接、模型、解析器），把"每记录一次"变成"每分区一次"。

```scala
import java.sql.DriverManager

// 场景：批量查询/写入数据库，每个分区复用一个连接
val enriched = userIds.mapPartitions(iter => {
  val conn = DriverManager.getConnection(url, user, pwd)  // 每分区1次
  val stmt = conn.prepareStatement("SELECT name FROM t WHERE id=?")

  val results = iter.map { id =>
    stmt.setLong(1, id)
    val rs = stmt.executeQuery()
    if (rs.next()) Some(rs.getString("name")) else None
  }

  stmt.close(); conn.close()   // 分区结束关连接
  results
})
```

> ✅ **正确写法**：`iter.map { ... }` 惰性流式处理
> 
> ❌ **错误写法**：`iter.toList.map { ... }` —— 先把整个分区拉进内存，大分区直接 OOM

### mapPartitionsWithIndex

**签名**：`mapPartitionsWithIndex((index, iter) => Iterator[U])`

**比 mapPartitions 多的能力**：知道当前是**第几个分区**。适合**调试、数据打标、分区级差异化处理**。

```scala
// 场景1：调试——观察数据是怎么分布的
rdd.mapPartitionsWithIndex { (idx, iter) =>
  iter.map(record => s"分区[$idx] => $record")
}.collect().foreach(println)

// 场景2：给每条数据打上来源分区标签
val tagged = rdd.mapPartitionsWithIndex { (idx, iter) =>
  iter.map(record => (idx, record))
}
```

**核心用途**：

- 排查**数据倾斜**（看哪个分区数据量特别大）
- 需要按分区做不同逻辑（如第 0 分区做特殊初始化）
- 给数据加"分区ID"用于后续追踪

### foreachPartition

**签名**：`foreachPartition(iter => Unit)`，**无返回值**，是 **Action**（立即触发计算）。

**核心用途**：**把数据写到外部存储**，每个分区一个连接，批量写入。

```scala
// 场景：批量写入 MySQL（最经典用法）
rdd.foreachPartition(iter => {
  val conn = DriverManager.getConnection(url, user, pwd)
  conn.setAutoCommit(false)
  val stmt = conn.prepareStatement("INSERT INTO log VALUES (?,?)")

  iter.foreach { case (k, v) =>
    stmt.setString(1, k)
    stmt.setInt(2, v)
    stmt.addBatch()                    // 攒批
  }
  stmt.executeBatch()                  // 批量提交
  conn.commit()

  stmt.close(); conn.close()
})
```

> 💡 **对比**：
> 
> `foreach`（每记录一次连接）→ 资源浪费；`foreachPartition`（每分区一次连接 + 批量提交）→ 正确姿势。

### partitionBy

**只对 `RDD[(K,V)]` 有效**，按指定的 **Partitioner**​ 重新划分数据。

**核心用途**：**控制 key 的分布**，让相同 key 进同一分区。这是 `join`、`groupByKey` 等算子性能的关键。

```scala
import org.apache.spark.HashPartitioner

// 场景：自定义分区数，优化后续聚合
val partitioned = pairRDD.partitionBy(new HashPartitioner(10))

// 自定义分区器：按 key 的首字母分到不同分区
class FirstCharPartitioner(num: Int) extends Partitioner {
  def numPartitions = num
  def getPartition(key: Any): Int =
    (key.toString.head.toInt % num + num) % num
}

val custom = pairRDD.partitionBy(new FirstCharPartitioner(4))
```

> ✅ **省 Shuffle 技巧**：如果后续要多次 `join`/`groupByKey`，先 `partitionBy` 一次并 `persist()`，后续聚合就不再 shuffle 了。

### repartition / coalesce

| 算子               | 能减少分区？ | 能增加分区？                           | 是否 Shuffle | 用途                       |
| ---------------- | ------ | -------------------------------- | ---------- | ------------------------ |
| `repartition(n)` | 能      | 能                                | shuffle    | 把记录重新分配到各个分区；            |
| `coalesce(n)`    | 能      | 默认不能，但RDD 可以显式开启 Shuffle，此时能增加分区 | 不 shuffle  | **默认把已有分区合并**，不重新分配单条记录。 |

假设原分区的记录数是 `1000 / 100 / 100 / 100`。同样从 4 个分区减到 2 个，二者区别：

- `repartition(2)`：通过 Shuffle 重新分配记录。 原来那 1000 条可以分到两个新分区，最终结果可以接近 `650 / 650`，但不保证完全相等。代价是额外的 Shuffle 开销。

- `coalesce(2)`：合并整分区。 假设把前两个合成一组、后两个合成一组，结果就是 `1100 / 200`。原来那个有 1000 条记录的分区不会被拆开，所以数据不均衡可能仍然存在。

```scala
// 场景1：分区太少，并行度不够 → 增大（必须 shuffle）
val more = rdd.repartition(100)

// 场景2：过滤后数据变少，分区太多太碎 → 减少（不 shuffle，高效）
val less = filteredRDD.coalesce(10)

// 场景3：把结果合并成1个文件输出（常见落盘需求）
rdd.coalesce(1).saveAsTextFile("single_output")
```

针对RDD`repartition(n)` 是对 `coalesce(n, shuffle = true)` 的封装，二者等价（DataFrame / Dataset 的 coalesce 没有 shuffle 参数）。实际写代码时，需要 Shuffle 就直接写 `rdd.repartition(n)`，意图更清楚。

总结：

- 数据已经比较均匀，只想减少分区（例如写出前想减少小文件），先考虑 `coalesce()``（不 shuffle，快）

- 想增加并行度，或希望缩减分区时顺便打散不均衡的数据，考虑 `repartition()`（要 shuffle 才能把数据摊开）。

- `coalesce(n, shuffle = true)` 等价于 `repartition(n)`

### 综合应用

```scala
// 需求：读日志 → 按userId分区 → 每个分区批量写库
val logs = sc.textFile("hdfs:///logs")

// 1. 调整并行度
val tuned = logs.repartition(20)

// 2. 解析 + 打分区标签（调试用）
val parsed = tuned.mapPartitionsWithIndex { (idx, iter) =>
  iter.flatMap(line => parse(line).map(rec => (idx, rec)))
}

// 3. 按 key 分区，优化后续处理
val keyed = parsed.map { case (_, rec) => (rec.userId, rec) }
                  .partitionBy(new HashPartitioner(10))

// 4. 每个分区一个连接，批量落库
keyed.foreachPartition(iter => {
  val conn = getConnection()
  try { iter.foreach { case (_, rec) => insert(conn, rec) } }
  finally { conn.close() }
})
```

## 2.4 基于分区操作的原理

分区操作的原理，可以拆分成两个问题：

- 问题1：为什么基于分区的操作在一个分区只会被执行一次？——依靠 Spark 的 **Task 调度模型**​ 和 **Iterator 惰性特性**。

- 问题2：为什么基于分区的操作可以复用同一个对象？——依靠 **Task 调度模型 + Iterator 特性 + 闭包生命周期与 Task 执行作用域**

### 2.4.1 Task 调度模型

已知，Spark 的 Task 调度模型规定：Task 是 Spark 并行执行的最小单位。**在同一个 Stage 内，每个分区对应生成一个 Task**。当 Task 运行时，它会反序列化用户函数，并对分配给自己的分区数据进行处理。

此外，`Iterator[T]`懒加载的特性，可以把一个分区内**所有记录的处理**就包装成为**一个`Iterator[T]`的处理**。举例：1000条记录对应1000次计算，可以包装成 1个`Iterator`的处理

- 普通 map 的数据流
  
  ```plain
  父RDD Iterator → 取1条 → f(记录) → 产出1条 → 取下一条 → ...
  // 分区有1000条记录 → 用户函数 f 被调用 1000 次
  ```

- mapPartitions 利用`Iterator`的数据流
  
  ```plain
  父RDD Iterator(iter) ──整个交给──> 你的函数g
                                  ↓
                           g 返回的 Iterator 被惰性消费
                                  ↓
                            产出 Iterator[U]
  // 分区有1000条记录 → g 只被调用 1 次 返回新的 Iterator
  // 当遇到Action后，Iterator[U] 内部的函数才开始迭代 1000 次
  ```

二者叠加，就会得到：**一个分区对应一个 Task，一个 Task 只调用一次分区函数（函数内部返回一个包装好的 `Iterator`）**， 关键机制是：Spark 的 RDD 计算链**基于 Iterator 逐层包裹**，而不是先把数据全部算完再传。

> 当然，这个“一次”是指单次 Task 成功执行。如果同一个 RDD 被多个 Action 触发且无缓存，或者发生 Task 重试，函数可能会被多次调用。但在单次计算上下文中，它确实是一次。

这时你可能会有疑问：反正计算执行时**还是要遍历并计算每一个元素**，那么为什么还要利用`Iterator[T]`懒加载的特性给他套一层？

——因为Iterator的惰性特性就可以使得处理分区的`Iterator[T]`时不在算子之间落盘，从而在保持高效的同时还不会OOM（out of memory）

### 2.4.2 Iterator的懒加载

前情提要：

Hive的计算引擎MapReduce就是因为生成的物理执行计划没有根据数据的特定（窄依赖）划分Task才会在Excutor执行时才发现数据的依赖，而内存又放不下所有的数据，就只能把算完的中间结果shuffle到硬盘存储（落盘）。

后面出现的Spark通过窄依赖和Pipeline / Stage / DAG 来优化执行过程，根据数据的计算逻辑提前规划好数据的计算位置，把可以放在一个节点执行完的计算都放在一个pipeline，这样直到pipeline执行完才会出现跨节点的数据依赖，省掉了大量不必要的落盘。

> 如果上面的两段总结看不懂，详见[【Spark01】Spark 是什么：组件、应用场景与发展简史](https://eleanora-lyh.github.io/MyLearningNotes/posts/spark/01spark%E6%98%AF%E4%BB%80%E4%B9%88/)中《4、详解Spark的出现契机》段落

那么你有没有想过这样的一个问题：即便没有其他节点数据的依赖，一个节点的内存真的足够完成pipeline里可以那么多计算吗？

换个说法：如果把pipeline里需要计算的数据全部从DataNode中加载到节点的内存，再进行计算，内存的大小能够用吗？

当然不够用！这时候`Iterator` 的 **懒加载（流式处理）特性** 开始发力了：惰性转换后的`Iterator[T]`在算子之间**逐元素传递、不物化整个分区**，上游算完一条立刻交给下游，避免一次性把整个分区拉进内存。

---

结合 2.4.1 的结论：一个分区，只对应一个Task，一个Task只调用一次`Iterator[T]`（内部是用户函数）就得到完成的逻辑过程：

```plain
RDD (N个Partition)
      ↓
   DAGScheduler 切分 Stage
      ↓
   TaskScheduler 为每个 Partition 生成一个 Task
      ↓
   Executor 上的一个 Core 跑这个 Task
      ↓
   Task 调用 RDD.compute(partition, context)
      ↓
   返回一个 Iterator[T]  ← 分区的全部记录（惰性，不物化）
      ↓
   你写的分区函数 Iterator[T] => Iterator[U] 作用于它
      ↓
   遇到Action时，Iterator[U]内部的函数开始计算，每次只加载一条处理，计算完后交给下游
```

> ⚠️ 注意：若在分区函数里写 `iter.toList` / `iter.toArray`，会主动掐断惰性链、一次性物化整个分区，大分区就会 OOM。这正是"惰性不物化"的反面教材。

### 2.4.3 Spark的闭包生命周期与 Task 执行作用域

Task 调度模型+Iterator的懒加载，保证了分区Iterator能够在Task执行时高效地执行自定义计算函数。那么除了高效的函数计算，这一套组合拳还有其他的应用场景吗？

——有的，我们知道在内存Driver定义的函数要想能在**其他节点**上执行必须通过序列化分发到各个Executor，再在Executor的本地反序列化才能执行。也就是说内存Driver定义的函数里**不能创建不可序列化的大对象**。

那是不是意味着Executor无法使用这样的大对象呢？当然不是，直接在Executor本地创建就行啦！

这个场景下，这套组合拳可以叠加**闭包生命周期**，在Executor本地定义分区函数再执行，使得一个分区内可以只需要创建一次连接的大对象，就可以在每次分区函数执行时复用。

```scala
// ❌ 错误：在Driver建好连接，序列化到Executor → 连接无法序列化
val conn = DriverManager.getConnection(url)
rdd.mapPartitions(iter => iter.map(x => conn.query(x)))  // 序列化失败

// ✅ 正确：连接在建在Executor侧（函数内部）
rdd.mapPartitions(iter => {
  val conn = DriverManager.getConnection(url)  // 在Executor上建
  iter.map(x => conn.query(x))
})
```

看下连接对象的复用是怎么实现的：

```plain
┌─────────────── Executor JVM ───────────────┐
│                                            │
│   Task (处理 Partition 0)                   │
│   ┌─────────────────────────────────┐      │
│   │  你的分区函数执行一次               │      │
│   │  ┌─────────────────────────┐    │      │
│   │  │ val conn = 建连接        │    │      │ ← 闭包变量conn存活于整个Task周期
│   │  │ iter.map { conn.xxx }   │    │      │
│   │  │ conn.close()            │    │      │
│   │  └─────────────────────────┘    │      │
│   └─────────────────────────────────┘      │
│                                            │
│   Task (处理 Partition 1)  ← 另一个Core      │
│   ┌─────────────────────────────────┐      │
│   │  又执行一次分区函数（独立的conn）    │      │
│   └─────────────────────────────────┘      │
└────────────────────────────────────────────┘
```

- 分区函数体执行一次，里面的 `val conn` 是个**局部变量**，生命周期横跨整个 Task（即整个分区的处理过程）
- 闭包捕获了这个 `conn`，`iter.map` 里每条记录都用**同一个 conn**
- 分区处理完，函数返回，`conn` 才被 GC

> ⚠️ 补一个易忽略的现实：**一个 Executor 有多个 Core，会并发跑多个 Task，每个 Task 各持一个 conn**。所以实际连接数 ≈ `Executor 核数 × 并发 Task 数`，而非"一个 Executor 一个连接"。配连接池时按此量级估算，否则容易打爆数据库连接。

# 3、外部进程操作

## 3.1 为什么需要基于外部进程的操作

Spark 本身运行在 JVM 上，主要使用 Scala、Java 等语言。但现实里大量**成熟工具是用别的语言写的**——现成的 C++ 生物信息程序、Perl 文本处理脚本、Shell 一行命令、R 统计脚本。让 Spark **直接调用外部程序处理数据**，比"重写一遍逻辑"划算得多。

这就是 `pipe` 的意义：`pipe()`是 Spark 提供的一个特殊算子，**把每个分区的数据通过标准输入传给一个外部进程，再回收它的标准输出**。

**但这与依赖包调用 API 完全不同**：

- `pipe()` 是**进程级隔离**，开销大，但可以用任何语言。
- 依赖包调用是**JVM 内调用**，高效，但只能用 JVM 语言（或 Scala/Java 可调用的库）。

> ⚠️ 生产环境中，`pipe()` 很少用于调用 API（因为性能差），更多用于复用已有的 Python 数据清洗脚本。

## 3.2 使用

```scala
// 准备一个外部脚本 process.sh
// #!/bin/bash
// while read line; do echo "处理结果: $line"; done

val rdd = sc.parallelize(Seq("a", "b", "c"), 2)
val piped = rdd.pipe("process.sh")
piped.collect()
// 输出：处理结果: a / 处理结果: b / 处理结果: c
```

也可以传参、传环境变量：

```scala
rdd.pipe(
  command = Seq("python3", "my_script.py", "--arg1", "val"),
  env = Map("MY_ENV" -> "123")
)
```

**执行过程**：

1. Spark Task 启动一个子进程（如 `process.sh`）。
2. Task 把分区数据通过 **stdin**​ 传给子进程。
3. 子进程处理数据，把结果写到 **stdout**。
4. Spark 读取 stdout 作为 RDD 元素。

## 3.3 原理

`pipe()` 和基于分区的 `mapPartitions` 是"一对兄弟"——两者都是"每分区一次"，但 `mapPartitions` 在 JVM 内复用对象，而 `pipe` 把计算甩给 JVM 外的独立进程。理解了这条分界线，pipe 的所有特性（能力、代价、坑）都能推导出来。

### 3.3.1 核心链路：分区 → 子进程 → 双向管道

```plain text
RDD (N个Partition，通常是 RDD[String])
      ↓
   pipe(command, env)  构建一个 PipeRDD
      ↓
   每个 Partition 生成一个 Task
      ↓
   Task 内：fork 一个子进程，执行 command（如 python/bash/c++程序）
      ↓
   建立两根管道：stdin（写给进程） + stdout（从进程读）
      ↓
   分区每条记录 → 写一行到子进程 stdin（\n 分隔）
      ↓
   子进程处理 → 往 stdout 输出 → Spark 逐行读回 → 成为新 RDD 的一条记录
```

和 `mapPartitions` 一样，`pipe` 产生的是 **PipeRDD，属于窄依赖（OneToOneDependency）**：

- "1 Partition = 1 Task"，一个分区对应 **fork 一个外部进程**，**不触发 Shuffle**，纯本地计算。只不过 Task 里干的不是调用函数，而是**拉起一个进程**本地运行。
- 分区数 = 启动的外部进程数。想控制并发进程数，就调**分区数**（`repartition` 后再 pipe）。

pipe 的原理决定了它有一个原生算子没有的硬约束：

> **外部程序必须已部署在每一个 Executor 节点上，且路径一致、版本一致。**

因为 `command` 只是在各 Executor 本地 `fork` 一个进程，Spark **不会**把你的脚本/二进制文件自动分发到集群。常见翻车：

- 脚本只在 Driver 或本地有，Executor 节点没有 → `command not found`，任务失败。
- 各节点程序版本不一致 → 结果不一致，且极难排查。
- 相对路径、依赖库、解释器环境（如某个 Python 包）在 Executor 上缺失。

**应对**：把外部程序打包分发（如随 `--files` 提交、放共享存储/容器镜像、或用配置管理工具预装到所有节点）。

### 3.3.2 数据流：面向"行"的文本管道

pipe 是**面向行**的，这是它和 mapPartitions 最大的使用差异。

```t4-templating
父RDD记录  →  toString  →  写一行到 stdin  ──>  外部进程  ──>  stdout 一行  →  新RDD记录
   "a"          "a"         "a\n"              (处理)        "结果:a\n"       "结果:a"
```

**约定**：

- 每条记录 `toString` 后作为**一行**写入进程 stdin，记录间以 `\n` 分隔。
- 进程往 stdout 写的**每一行**​ → 变成新 RDD 的一条 `String`。
- 记录必须是**文本友好**的；复杂对象会被 `toString`，所以 pipe 基本只用于 `RDD[String]`。

> 数据流经管道时经历了 **对象→字符串→字节流→（进程内解析）→字节流→字符串**​ 的多重编解码，这是它比原生算子慢的根源之一。

### 3.3.3 底层实现：PipeRDD.compute

源码层面（简化），核心在 `PipeRDD` 的 `compute`：

```scala
override def compute(split: Partition, context: TaskContext): Iterator[String] = {
  // 1. 拼接命令（可含环境变量、自定义 Shell）
  val command = Seq("bash", "-c", s"$cmdPrefix $commandStr")
  // 2. 用 Spark 封装的 Shell 拉起子进程
  val builder = new ProcessBuilder(command.asJava)
  // 3. 启动进程，拿到 stdin/stdout/stderr 流
  val process = builder.start()

  // 4. 启动一个写线程：把分区数据逐行喂给进程 stdin
  new Thread { writeLines(process.getOutputStream, parentIter) }.start()

  // 5. 主流程：把 stdout 包装成一个惰性 Iterator 返回
  new Iterator[String] {
    def hasNext = ...            // 进程还在输出或缓冲区有数据
    def next()  = readLine(...)  // 读一行
  }
}
```

**几个关键设计**：

- **写 stdin 是独立线程**，读 stdout 在主流程，避免"写满管道缓冲区把进程堵死"或"进程输出填满缓冲区把自己堵死"的死锁。
- 返回的仍是 **惰性 `Iterator[String]`**——和 mapPartitions 一样，pipe **不会把整个分区一次性灌进进程**，而是边写边读、流式处理，所以同样**不 OOM**。
- stderr 通常被重定向打印到 Executor 日志，方便调试外部程序报错。

## 3.4 常见用处

- **复用已有命令行/脚本工具**：awk、sed、grep、自定义 C++/Python/R 程序。
- **多语言混合计算**：核心逻辑用 Spark，特殊算法（如某专业库）用外部程序。
- **快速原型/胶水**：不想为一次性处理写完整 Spark 算子，直接 pipe 一个脚本。
