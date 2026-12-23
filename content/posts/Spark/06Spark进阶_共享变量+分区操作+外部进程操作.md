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

**Spark 的惰性计算（Lazy Evaluation）**意味着 Transformation 在定义时不会立即执行。Action 决定要计算哪些数据，但并不保证 Transformation 的代码正好执行一次。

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

| 算子                         | 类型             | 作用                                               | 与 map/foreach 的区别 |
| -------------------------- | -------------- | ------------------------------------------------ | ----------------- |
| `mapPartitions`            | Transformation | 对每个分区应用一个函数，函数参数是 `Iterator[T]`，返回 `Iterator[U]` | 一个分区只调用一次函数       |
| `mapPartitionsWithIndex`   | Transformation | 同上，但额外提供分区索引                                     | 可知道数据来自哪个分区       |
| `foreachPartition`         | Action         | 对每个分区应用一个函数，无返回值                                 | 常用于写外部存储          |
| `partitionBy`              | Transformation | 按指定的 Partitioner 重新分区                            | 用于自定义分区逻辑         |
| `repartition` / `coalesce` | Transformation | 调整分区数量                                           | 改变并行度             |

> 💡 注意：`mapPartitions` 是**惰性**的（Transformation），`foreachPartition` 是**立即执行**的（Action）。

## 2.3 使用

### mapPartitions——分区级Transformation（最常用）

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

### mapPartitionsWithIndex——带分区编号的Transformation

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

### foreachPartition——分区级 Action（写库首选）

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

### repartition / coalesce —— 调整分区数量

| 算子               | 是否 Shuffle         | 用途                    |
| ---------------- | ------------------ | --------------------- |
| `repartition(n)` | ✅ **会**​ shuffle   | 增/减分区都行，数据重新均衡分布      |
| `coalesce(n)`    | ❌ 默认**不**​ shuffle | **只减**分区，把多个分区合并（窄依赖） |

```scala
// 场景1：分区太少，并行度不够 → 增大（必须 shuffle）
val more = rdd.repartition(100)

// 场景2：过滤后数据变少，分区太多太碎 → 减少（不 shuffle，高效）
val less = filteredRDD.coalesce(10)

// 场景3：把结果合并成1个文件输出（常见落盘需求）
rdd.coalesce(1).saveAsTextFile("single_output")
```

> ⚠️ **关键区别**：
> 
> - **增大分区**​ → 只能用 `repartition`（要 shuffle 才能把数据摊开）
> - **减少分区**​ → 优先 `coalesce`（不 shuffle，快），除非想要均衡分布才用 `repartition`
> - `coalesce(n, shuffle = true)` 等价于 `repartition(n)`

## 2.4 基于分区的原理

看一下为什么每个分区调用一次函数？

1. Partition 与 Task 的关系
- Partition 是 RDD 数据划分的基本单位，Task 是 Spark 调度执行的基本单位。

- Spark 将 Job 划分为多个 Stage，并为 Stage 中需要计算的分区安排 Task。

- Spark 的 Task 主要分为 `ShuffleMapTask` 和 `ResultTask`，分别负责产生 Shuffle 输出和计算最终结果。

- `mapPartitions()` 将当前分区的数据以 `Iterator` 形式传给用户函数。在一次 Task 执行尝试中，外层用户函数通常调用一次。

普通 `map()`：

```
Task 处理分区
  → 对元素 1 调用函数
  → 对元素 2 调用函数
  → 对元素 3 调用函数
```

`mapPartitions()`：

```
Task 处理分区
  → 对分区 Iterator 调用一次函数
  → 返回新的 Iterator
  → 下游逐条消费结果
```

2. Iterator 的流式处理

```
def mapPartitionsf: Iterator[T] => Iterator[U],
  preservesPartitioning: Boolean = false
: RDD[U]
```

- 输入是分区的迭代器，而不是预先加载的数组。

- 可以逐条处理元素，不需要一次性加载整个分区。

- 返回的迭代器可以被同一 Stage 内的下游窄依赖算子继续消费，形成流水线。

- 如果主动使用 `toList`、`toArray` 等操作，则可能将整个分区物化到内存中。

- Task 重试、Stage 重算或重复执行 Action 时，`mapPartitions()` 可能再次执行。
3. 为什么能够降低开销？

`mapPartitions()` 最大的优势并不是自动减少数据计算量，而是允许把初始化、资源获取、批量处理等操作放在分区级别执行。

例如，创建一次客户端处理分区中的多条记录，而不是为每条记录都创建客户端。

因此，`mapPartitions()` 适合数据库连接复用、批量请求、分区级初始化等场景；对于简单的逐条数学运算，普通 `map()` 通常更直接。



需要注意：每个分区执行一次是指每次 Task 尝试中的调用粒度，不代表失败重试或多个 Action 下绝对只执行一次。



- `mapPartitions` 外层函数：每个 Partition 调用一次。

- `createClient()`：每个 Partition 调用一次。

- `iterator.map()`：仍然逐条处理 Partition 中的记录。

- 返回 `Iterator`：产生新 RDD 中的记录。
  
  

# 3、外部进程操作

## 3.1 为什么需要基于外部进程的操作

Spark 本身运行在 JVM 上，主要使用 Scala、Java 等语言。但现实里大量**成熟工具是用别的语言写的**——现成的 C++ 生物信息程序、Perl 文本处理脚本、Shell 一行命令、R 统计脚本。让 Spark **直接调用外部程序处理数据**，比"重写一遍逻辑"划算得多。

这就是 `pipe` 的意义：**把每个分区的数据通过标准输入喂给外部进程，再回收它的标准输出**。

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

## 3.3 原理

- 底层是 `PipeRDD`：每个分区启动一个子进程，Spark 把分区数据**逐行写入子进程 stdin**，同时**异步读取子进程 stdout**​ 组成新分区。
- 记录必须是**文本友好**的（pipe 面向行），复杂对象会先 `toString`，所以通常用于 `RDD[String]`。
- **性能与运维代价**：
  - 每个分区 fork 一个进程，进程启停有开销，分区多时开销明显。
  - 数据在 Executor 与外部进程间走**管道 + 序列化为文本**，有编解码成本。
  - 依赖外部程序**必须已部署在每个 Executor 节点**上，且版本一致，否则任务失败（集群环境下这是最大的坑）。
- 相比用原生算子或 UDF，pipe 通常更慢、更难调试，一般作为"复用存量工具"的补充手段，而非首选。

## 常见用处

- **复用已有命令行/脚本工具**：awk、sed、grep、自定义 C++/Python/R 程序。
- **多语言混合计算**：核心逻辑用 Spark，特殊算法（如某专业库）用外部程序。
- **快速原型/胶水**：不想为一次性处理写完整 Spark 算子，直接 pipe 一个脚本。
