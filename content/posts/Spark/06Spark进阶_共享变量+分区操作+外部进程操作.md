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

在集群模式下，Spark 会序列化传给 RDD 操作的函数及其捕获的变量，Executor 上的 Task 使用反序列化后的闭包执行。这就是 Spark 的**闭包序列化机制**。此时Task 修改的是自己的**本地变量副本**，不会回写 Driver 端的原始变量。

但是，有时候需要在多个任务之间共享变量，或者在任务(Task)和任务控制节点(Driver Program)之间共享变量。

Spark 的累加器（Accumulator）和广播变量（Broadcast Variable），就是 Spark 提供的两种特殊的**共享变量**机制。

理解它们之前，最重要的是先搞清楚一个问题：为什么多个任务之间的变量不能共享？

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

Spark 的 Driver 负责构建任务，Executor 负责执行任务。代码看着是同一个变量，但Spark 的**闭包序列化机制**使得Executor上用的同名变量是其副本。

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

- **累加器**：Executor 处理数据时，如何**将统计信息汇总**给 Driver？

- **广播变量**：Driver 如何**高效地**把一份大型只读数据提供给多个 Executor？

两者都是 Spark 的共享变量机制，但方向相反、用途不同。累加器是 Executor 向 Driver 的**只写汇总**，用于统计计数；广播变量是 Driver 向 Executor 的**只读分发**，用于共享大变量；

## 1.2 累加器

假设我们正在处理一个包含大量记录的 RDD，我们希望统计：

- 有多少条记录的格式是非法的（不是数字就标记为格式错误）？

通过spark执行必然会出现多个Task，**累加器允许多个 Task 对同一个逻辑变量贡献增量**，Spark 再将这些增量汇总，使 Driver 能够读取最终结果。

```scala
val invalidCount = sc.longAccumulator("InvalidRecords") //定义累加器的
val data = Seq("100", "200", "abc", "300", "xyz")
val rdd = sc.parallelize(data, 2)

val result = rdd.flatMap { value =>
  // 如果非空且是数字，则赋值为数字，否则赋值None
  val parsed =
    if (value.nonEmpty && value.forall(_.isDigit)) {
      try Some(value.toInt)
      catch {
        case _: NumberFormatException => None
      }
    } else {
      None
    }
  // 如果是None则invalidCount
  if (parsed.isEmpty) invalidCount.add(1L)
  // 同时返回合法的记录
  parsed
}.collect()

println(result.toList)   // List(100, 200, 300)
println(invalidCount.value) // 2
```

> 注：这个例子只接受不带符号、且能解析为 `Int` 的数字字符串。像 `2147483648` 这样超出 `Int` 范围的字符串，也会计入无效记录，而不是让 Task 因解析失败而退出。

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

现在看下累加器变量是怎么实现在各自的Task内局部聚合，并最终合并到Driver中。整个过程分为三个阶段：

| 阶段          | 发生位置       | 主要操作                                                                |
| ----------- | ---------- | ------------------------------------------------------------------- |
| **初始化**​    | Driver     | 创建累加器并注册，分配唯一 ID，定义聚合逻辑（如加法）                                        |
| **生成零值副本**​ | Driver     | 当 DAGScheduler 将 Task 序列化发送到 Executor 时，会调用累加器的 `copyAndReset()` 方法 |
| **局部聚合**​   | 各 Executor | 各 Task 反序列化得到独立的**零值副本**，在本地累加                                      |
| **全局合并**​   | Driver     | 任务完成后，Driver 将所有局部结果通过 `merge()` 合并为最终值                             |

#### 初始化

在 Spark 中，可以使用 `SparkContext.longAccumulator()` 创建一个长整型累加器。

```scala
val invalidCount = sc.longAccumulator("InvalidRecords")
println(invalidCount.value) // 0
```

- `"InvalidRecords"` 是累加器的名称，方便在 Spark UI 中识别。

- 初始值为 `0L`。

- `invalidCount.value` 在 Driver 中读取当前累计值。

创建累加器时，Spark 内部会为它分配一个 ID用于唯一标识 逻辑累加器`invalidCount`，并在 Driver 端进行注册。同一累加器的不同 Task 副本保留相同的逻辑 ID，这样后续在 Driver 中就可以凭此ID识别合并各Task副本的值。

#### Task序列化前：生成零值副本

累加器不仅保存一个数值，还需要知道如何进行更新和合并。所以初始化时会通过 `AccumulatorV2[IN, OUT]` 抽象类定义这些操作

```scala
abstract class AccumulatorV2[IN, OUT] extends Serializable
```

其中`IN` 和 `OUT` 是两个泛型：

- **`IN`**：输入类型，即 `add(IN)` 接收的参数类型。表示每次更新时传入的数据类型。
- **`OUT`**：输出类型，即 `value` 返回的类型。表示最终聚合结果的类型。

**举例**：

- 统计错误记录数：`IN = Long`，`OUT = Long`（每次加 1，最终返回总数）
- 求平均值：`IN = Double`（每次添加一个值），`OUT = (Double, Long)`（返回总和和计数）
- 收集所有错误日志：`IN = String`，`OUT = List[String]`

`AccumulatorV2[IN, OUT]`抽象类定义了如下方法（如果自定义累加器则必须实现它们）：

| 方法                              | 作用                              |
| ------------------------------- | ------------------------------- |
| `isZero: Boolean`               | 判断当前是否为零值状态                     |
| `copy(): AccumulatorV2`         | 复制当前累加器                         |
| `reset()`                       | 重置累加器为零值                        |
| `copyAndReset(): AccumulatorV2` | 复制累加器并重置为零值（用于 Task 序列化时生成零值副本） |
| `add(IN)`                       | 向累加器添加值（在 Executor 端调用）         |
| `merge(AccumulatorV2)`          | 合并另一个同类型累加器（在 Driver 端调用）       |
| `value: OUT`                    | 返回当前累加器的值（在 Driver 端读取）         |

其中 `add` 和 `merge` 是最核心的两个方法：

- `add` 定义了**局部聚合逻辑**（每个 Task 内如何累加）
- `merge` 定义了**全局合并逻辑**（Driver 如何把多个 Task 的结果合并）

> 在 Spark 2.x 之后，旧的 `Accumulator` 被废弃，取而代之的就是 `AccumulatorV2`。自定义累加器必须**继承这个抽象类**，并实现其中定义的抽象方法，然后通过 `SparkContext.register()` 注册才能使用。

当 DAGScheduler 将 Task 序列化发送到 Executor 时，会调用累加器的 `copyAndReset()` 方法。给**每个 Task 的是一个全新的、零值的累加器副本**，与主累加器逻辑 ID 相同，但状态独立。这保证了 Task 之间无竞争条件。

#### 局部聚合（Executor 端，Task 内）

Executor 端各个Task 内反序列化得到**一个全新的、零值的累加器副本**，与主累加器逻辑 ID 相同，但状态独立。

Task 执行用户函数，调用 `invalidCount.add(1L)`

- Task 1 处理分区 0：无累加
- Task 2 处理分区 1：`add(1L)`, `add(1L)` → `invalidCount=2`

每个 Task 只修改自己的副本，互不干扰。这就是**局部聚合**。

Task 完成后，将累加器副本的更新（序列化后）随任务结果发送回 Driver。Driver 根据累加器的逻辑 ID，找到对应的主累加器。

除此之外，Executor 的心跳机制也可以携带任务指标的中间更新，供调度器和 Spark UI 使用。但必须区分两种信息：

| 更新类型           | 用途                     |
| -------------- | ---------------------- |
| Task 完成时的累加器更新 | 用于 Driver 对用户累加器进行正式合并 |
| 心跳携带的中间指标      | 主要用于任务监控和 Spark UI 展示  |

对于普通用户自定义累加器，不能把 Spark UI 上的中间指标更新等同于 Driver 代码中的 `counter.value` 已经更新。

Action 执行期间，`acc.value` 可能只包含已经合并的部分更新。要读取本次执行后的累计值，应等待 Action 成功完成。即便 Action 成功，Transformation 重算仍可能使计数偏大。

#### 全局合并

Driver 合并时依靠累加器对象之间的 `merge()`方法，由于Spark 的 Task 是并行执行的，完成顺序不确定，同时 Driver 接收局部结果的顺序也不一定固定。所以如果聚合操作依赖顺序，就可能导致同一批数据在不同运行中得到不同结果。

**这要求聚合逻辑在数学上满足以下三条代数定律**：

- **交换律**：`a.merge(b) ≡ b.merge(a)`

- **结合律**：`(a merge b) merge c ≡ a merge (b merge c)`

- **零值单位元**：`a merge zero == a`

不满足这些定律的操作（比如**求平均值**，因为 `(a+b)/2` 不满足结合律）**不能直接用作累加器**。只能通过自定义累加器来保证分布式下的平均值是准确的，详见后面的小节。

#### 为什么这样设计？

如果所有 Task 都直接修改 Driver 中的同一个变量，就会面临两个问题：

- 跨进程访问成本：每次更新都需要跨网络通信。

- 并发更新问题：多个 Task 同时修改同一状态，需要同步协调。

通过本地副本，Spark 避免了这种逐条远程更新。

所以Task 在处理数据时执行：`invalidCount.add(1L)`时，它不会立即通过网络通知 Driver。

### 1.2.2 内置累加器

Spark 提供了几种常用的内置累加器，通过 `SparkContext` 的方法创建：

| 方法                                  | 类型                         | 初始值    | 用途            |
| ----------------------------------- | -------------------------- | ------ | ------------- |
| `sc.longAccumulator(name)`          | `LongAccumulator`          | 0L     | 计数（如错误记录数）    |
| `sc.doubleAccumulator(name)`        | `DoubleAccumulator`        | 0.0    | 求和（如总金额）      |
| `sc.collectionAccumulator[T](name)` | `CollectionAccumulator[T]` | 空 List | 收集元素（如错误日志列表） |
| `sc.namedAccumulators`              | 批量创建                       | -      | 一次创建多个命名累加器   |

**使用示例：**

```scala
val longAcc = sc.longAccumulator("ErrorCount")
val doubleAcc = sc.doubleAccumulator("TotalAmount")
val listAcc = sc.collectionAccumulator[String]("ErrorLogs")

rdd.foreach { x =>
  if (x < 0) {
    longAcc.add(1L)
    doubleAcc.add(x.toDouble)
    listAcc.add(s"Negative value: $x")
  }
}
```

### 1.2.3自定义累加器

除了上面的内置累加器，其他跨Task需要聚合的统计就只能使用自定义的累加器。比如**求平均值**，因为 `(a+b)/2` 不满足结合律）**不能直接用作累加器**。

但是可以通过自定义累加器实现抽象类`AccumulatorV2`的方法实现，分别统计总和与数量的累加量，现在看下 `add()`、`copyAndReset()` 和 `merge()` 之间是如何协作的。

#### 定义

```scala
import org.apache.spark.util.AccumulatorV2
// 自定义累加器，IN为Long类型接收新数，OUT为(Long, Long)分别表示sum, count
class AverageAccumulator
  extends AccumulatorV2[Long, (Long, Long)] {
  // 平均值=总值/计数，既然平均值不能merge就分别merge总值和计数
  private var sum = 0L
  private var count = 0L

  // 定义判断是否处于零值状态
  override def isZero: Boolean =
    sum == 0L && count == 0L

  // 定义创建独立副本
  override def copy(): AverageAccumulator = {
    val acc = new AverageAccumulator()
    acc.sum = this.sum
    acc.count = this.count
    acc
  }

  // 定义重置为零值
  override def reset(): Unit = {
    sum = 0L
    count = 0L
  }

  // 定义局部聚合：Task的本地更新
  override def add(v: Long): Unit = {
    sum += v
    count += 1L
  }

  // 定义全局聚合：Driver合并局部结果
  override def merge(
      other: AccumulatorV2[Long, (Long, Long)]
  ): Unit = {
    val (otherSum, otherCount) = other.value
    sum += otherSum
    count += otherCount
  }

  // 定义取值：Driver 读取结果
  override def value: (Long, Long) =
    (sum, count)
}
```

这里需要特别注意：

- `add()` 接收的是单条输入数据。

- `merge()` 接收的是另一个累加器的局部聚合状态。

- `copy()` 必须创建独立副本。如果内部包含可变集合，也需要正确复制这些集合，避免不同副本共享可变状态。

- 空输入没有平均值。示例用 `None` 表示无数据，避免直接用 `0.0 / 0` 得到 `NaN`。

- 这里自定义累加器是为了展示实现原理；Spark 内置的 `LongAccumulator` 已提供 `sum`、`count` 和 `avg`。真实业务中精确计算平均值，应该优先使用 RDD 的 `aggregate()` 或 DataFrame 的 `avg()`。

#### 使用

```scala
// 实例化一个平均值累加器
val avgAcc = new AverageAccumulator()
// 注册到Driver，分配唯一 ID
sc.register(avgAcc, "AverageAccumulator")
// 构造测试数据，将其分布到两个分区
val rdd = sc.parallelize(
  Seq(10L, 20L, 30L, 40L),
  2
)
// 执行Action，将数据丢给个分区执行自定义累加器
rdd.foreach { x =>
  avgAcc.add(x)
}
// 取出累加器的sum和count
val (sum, count) = avgAcc.value
// 计算平均值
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

注意：自定义累加器时 `sc.longAccumulator("InvalidRecords")` 内部已经帮你调用了 `register()`，等价于

```scala
val invalidCount = new LongAccumulator
sc.register(invalidCount, "InvalidRecords")  // 内置方法已经帮你做了
```

Spark **不知道你什么时候创建自定义累加器、也不知道它的类型**，所以无法自动注册。你必须显式告诉 SparkContext：“这个累加器要参与分布式计算，请给它分配 ID 并纳入管理。”

```scala
// 实例化一个平均值累加器
val avgAcc = new AverageAccumulator()
// 注册到Driver，分配唯一 ID
sc.register(avgAcc, "AverageAccumulator")
```

如果不注册，累加器就只是一个普通的本地对象，`add()` 只会修改本地副本，Driver 永远不会收集它的更新。

#### AccumulatorV2抽象类

看完上面自定义累加器的过程，你可能会有疑惑：为什么累加器是通过抽象类来实现而不是接口？学过后端的同学估计面试的时候都背过这个答案：

| 维度          | 接口（Interface / Trait）                     | 抽象类（Abstract Class）            |
| ----------- | ----------------------------------------- | ------------------------------ |
| **设计目的**​   | 定义 **（can-do），适合定义不同类型对象都能具备的能力**（API 规范） | 定义 **“（is-a），适合具有共同状态和实现的对象”** |
| **方法实现**​   | 可以有抽象方法<br/>default、static修饰的具体方法         | 可以有抽象方法<br/>任何具体方法             |
| **字段**​     | 接口不能有实例字段（只有 static final）                | 可以有实例字段                        |
| **构造参数**​   | 不能有构造参数                                   | 可以有构造参数（主构造器）                  |
| **继承/实现**​  | 类可以实现多个接口（多继承）                            | 类只能继承一个抽象类（单继承）                |
| **初始化时机**​  | 由实现类决定                                    | 实例化子类时先初始化父类                   |
| **典型使用场景**​ | 定义跨家族的能力（如 `Serializable`、`Runnable`）     | 为一组相关类提供公共基类和默认行为              |

结合自定义累加器的实现过程，就能得出结论了：

- 状态管理
  
  - 累加器必须维护内部状态（如 `private var sum: Double`），抽象类可以直接定义字段，而接口（在 Java 中）不能。

- 生命周期方法
  
  - `AccumulatorV2` 定义了一系列与容错和序列化相关的方法：
    
    - `copyAndReset()`：在 Task 序列化时，为每个 Task 生成一个**独立的零值副本**。这是实现 exactly-once 的关键——每个 Task 只修改自己的副本，互不影响。
    
    - `merge()`：Driver 端合并多个 Task 的副本。通过 `TaskAttempt` 去重，保证同一个 Task 的多次 Attempt 只合并一次。
    
    - `isZero`、`reset`、`copy`：支持状态重置和复制，确保容错时状态正确。
  
  - 而接口（在 Java 中）不能有具体方法，无法保证生命周期的正确

- 模板方法模式
  
  - `AccumulatorV2` 将通用的注册、序列化逻辑放在抽象类中，子类只需实现核心聚合逻辑（`add`、`merge`、`value`）。这降低了自定义累加器的门槛。
  
  - 虽然接口也可以写抽象类，但是前两条已经否决了接口无法实现。

### 1.2.4 累加器特点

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

`map` 是 Transformation，不会立即执行，只有被 Action（`count`、`collect`）触发才会计算。由于 `mapped` 没有被 `cache()`，两次 Action 都会重新执行从 `rdd` 开始的整个血缘链，导致 `map` 被执行两次，累加器加了两次。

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

#### 累加器的容错核心 exactly-once

**exactly-once**​ 是分布式系统中的一个一致性保证级别，指的是：**每条数据或每个操作，在系统整个处理生命周期中，只会被成功处理一次，不会因为重试、故障、重复提交而导致结果重复或丢失。**

在 Spark 累加器的语境下，它的含义是：

Spark 保证：在 Action 中使用的累加器，**每个 Task 的更新只会被合并到最终结果中一次**。即使该 Task 失败重试、推测执行，Driver 也不会重复计算同一个 Task 的多次 Attempt 的更新，只在首次接收成功结果时合并其更新。

> ⚠️ 注意：这个保证**仅限于 Action 中的累加器**。Transformation 中的累加器因为惰性计算可能被多次触发，不保证 exactly-once。

那么Spark 累加器如何实现 exactly-once？

Driver 端以 `TaskAttemptNumber`（或 `TaskAttemptID`）为键，对来自同一个 Task 的多个 Attempt 的更新进行**去重合并**。

只有成功完成的 Task 的更新才会被计入，失败 Attempt 的更新会被丢弃。因此，即使 Task 重试，累加器的值也不会因为重试而增加。

> **对比其他语义：**
> 
> - **at-most-once（最多一次）**：数据可能丢失，但不会重复。
> - **at-least-once（至少一次）**：数据不会丢失，但可能重复（如 Kafka 的默认消费语义）。
> - **exactly-once（精确一次）**：既不丢失也不重复，是最高级别的一致性保证。

### 1.2.4 使用建议

**内置累加器**：`longAccumulator`、`doubleAccumulator` 等，适合简单计数

**自定义累加器**：继承 `AccumulatorV2`，当内置累加器无法满足需求时，就需要自定义 `AccumulatorV2`。常见场景：

| 场景                 | 为什么内置不够                       | 自定义方案                                                                   |
| ------------------ | ----------------------------- | ----------------------------------------------------------------------- |
| **求平均值**​          | 需要同时维护总和和计数                   | `AverageAccumulator extends AccumulatorV2[Double, (Double, Long)]`      |
| **求中位数/百分位数**​     | 需要收集所有值或维护近似结构                | 自定义 `MedianAccumulator`，内部用 `ArrayBuffer` 或 `TDigest`                   |
| **TopN 统计**​       | 需要维护一个有序集合                    | `TopNAccumulator extends AccumulatorV2[T, List[T]]`，内部用 `PriorityQueue` |
| **错误日志收集(去重)**     | `collectionAccumulator` 会重复收集 | 自定义 `SetAccumulator`，内部用 `HashSet`                                      |
| **多维度计数(如 PV/UV)** | 需要同时维护多个指标                    | `StatsAccumulator extends AccumulatorV2[Event, Stats]`                  |
| **自定义聚合逻辑**​       | 业务特定的合并规则                     | 实现 `add` 和 `merge` 方法                                                   |

## 1.3 广播变量

**闭包序列化机制**：当 Spark 将函数发送到 Executor 时，函数捕获的所有变量都会被**序列化一份拷贝**发送到每个 Task。Task 执行前要反序列化这些数据。

举个例子，假设有一个 **100MB 的黑名单规则文件**，你需要在 `map` 中判断每条记录是否在黑名单里：

```scala
val blacklist = Source.fromFile("blacklist.txt").mkString  // 100MB 字符串
rdd.map(record => {
  if (blacklist.contains(record)) "BLOCKED" else "OK"
}).collect()
```

**问题来了：**

- 如果 RDD 有 100 个分区 → 生成 100 个 Task
- 每个 Task 都会收到一份 **100MB 的 `blacklist` 副本**
- 网络传输总量 = 100 × 100MB = **10GB**
- 每个 Executor 如果有 2 个 Core（跑 2 个 Task），光黑名单就占用 200MB 内存

**这就是广播变量要解决的问题：让每个 Executor 只缓存一份只读数据，Task 共享这份数据。**

### 1.3.1 普通闭包变量 vs 广播变量

| 对比维度 | 普通闭包变量                    | 广播变量                                 |
| ---- | ------------------------- | ------------------------------------ |
| 分发粒度 | **Task 级别**（每个 Task 一份副本） | **Executor 级别**（每个 Executor 一份）      |
| 网络开销 | 分区数 × 变量大小                | Executor 数 × 变量大小（实际更少，见 Torrent 机制） |
| 内存占用 | 每个 Task 各占一份              | 每个 Executor 只占一份，Task 共享             |
| 可变性  | 不可变（副本修改不影响 Driver）       | **只读**（Driver 端可更新，但需手动处理）           |

### 1.3.2 底层原理

#### Torrent 广播机制

Spark 的广播变量默认使用 **TorrentBroadcast**（类似 BitTorrent 下载协议），核心思想是 **P2P 分发**。而不是简单的 Driver 单点推送。

| 方式                 | 流程                              | 缺点                          |
| ------------------ | ------------------------------- | --------------------------- |
| **传统广播**（已废弃）      | Driver 把数据发给每个 Executor         | Driver 带宽成为瓶颈，Executor 越多越慢 |
| **Torrent 广播**（默认） | Driver 先把数据分块，Executor 下载块后互相传播 | 负载分散，扩展性好                   |

```mermaid
flowchart TD
    Driver["Driver<br/>将变量分块（Block）<br/>存入 BlockManager"]
    E1["Executor 1<br/>下载 Block 1,2"]
    E2["Executor 2<br/>下载 Block 2,3"]
    E3["Executor 3<br/>从 E1/E2 获取 Block"]
    
    Driver -->|"分块1"| E1
    Driver -->|"分块2"| E1
    Driver -->|"分块2"| E2
    Driver -->|"分块3"| E2
    E1 -->|"已有Block分享"| E3
    E2 -->|"已有Block分享"| E3
    
    classDef green fill:#d5f5e3,stroke:#27ae60
    class E1,E2,E3 green
```

**步骤拆解：**

1. **Driver 端分块**：Driver 将广播变量序列化成多个小块（默认 4MB 一块），存入自己的 **BlockManager**（Driver 也有 BlockManager）。
2. **Executor 请求**：当 Task 第一次需要广播变量时，Executor 的 BlockManager 会向 Driver 请求所需的块。
3. **Executor 互相传播**：一旦某个 Executor 下载了某个块，其他 Executor 可以从它那里获取该块（类似 BT 下载中的“做种”）。
4. **本地组装**：Executor 拿到所有块后，在本地反序列化组装成完整变量，缓存到 BlockManager 中。
5. **Task 共享**：同一个 Executor 内的所有 Task 直接从 BlockManager 内存中读取广播变量，无需再次下载。

这样 Driver 不再是单点瓶颈，随着 Executor 增多，分发速度反而可能加快（因为更多节点可以分享数据）。这在大规模集群（几百个节点）中优势极其明显。

#### 广播变量的生命周期

| 阶段      | 发生位置                  | 做了什么                                                  |
| ------- | --------------------- | ----------------------------------------------------- |
| **创建**​ | Driver                | `sc.broadcast(data)` → 序列化分块 → 存入 Driver BlockManager |
| **分发**​ | Executor 间            | Task 首次访问时触发下载，通过 Torrent 机制从 Driver 或其他 Executor 获取块 |
| **缓存**​ | Executor BlockManager | 反序列化后缓存，后续 Task 直接读取                                  |
| **销毁**​ | Driver 或手动            | `unpersist()` 释放内存，或 SparkContext 停止时自动清理             |

### 1.3.3 广播变量的使用

```scala
// 1. 在 Driver 端创建广播变量
val blacklist = Set("spam", "fraud", "bot")
val bcBlacklist = sc.broadcast(blacklist) //关键代码

// 2. 在 Task 中读取（通过 .value）
val result = rdd.filter(record => {
  val black = bcBlacklist.value  // 从 Executor BlockManager 读取
  !black.contains(record)
}).collect()

// 3. 使用完毕后释放（可选，但推荐）
// 如果缓存被释放，后续访问可能需要重新获取，所以不保证每个 Executor 只接收一次。
bcBlacklist.unpersist()
// 如果确定后续不会再使用，就执行永久销毁 broadcastDict.destroy() 使其不能继续使用
```

这里的关键代码是：

```scala
val bcBlacklist = sc.broadcast(blacklist)
```

以及 Executor 端的：

```scala
val black = bcBlacklist.value
```

同一个广播变量可以跨 Stage 使用。同一 Executor 上的多个 Task 通常可以复用本地缓存的广播值；

广播值应视为只读：不要修改广播时传入的原对象，也不要修改 `.value` 返回的可变对象。同一个 Executor 上的 Task 可能共享本地缓存的对象，而这些修改不会同步到其他 Executor。

#### 与 mapPartitions结合（生产环境经典组合）

```scala
// 广播一个配置对象
val config = Map("threshold" -> 100, "enableFilter" -> true)
val bcConfig = sc.broadcast(config)

rdd.mapPartitions(iter => {
  // 每个分区（Task）只读取一次广播变量
  val threshold = bcConfig.value("threshold")
  iter.filter(_ > threshold)
})
```

**优势**：广播变量在 Executor 级别共享，`mapPartitions` 在 Task 级别复用，两者结合实现 **零重复数据传输 + 零重复对象创建**。

#### 更新机制

Spark 的广播变量是**不可变的**。如果需要更新广播变量（如每天更新的黑名单），必须手动处理：

```scala
// 旧版本
bcBlacklist.unpersist()  // 释放所有 Executor 上的缓存
// 创建新广播变量
val newBc = sc.broadcast(newBlacklist)
```

**注意**：在 `unpersist()` 和重新广播之间，正在运行的 Task 可能还在用旧值，所以更新广播变量通常用于**新启动的 Stage**，而不是正在运行的 Task。

### 1.3.4 使用建议

| 坑点                    | 说明                                                 | 正确做法                                   |
| --------------------- | -------------------------------------------------- | -------------------------------------- |
| **广播变量不能太大**​         | 默认最大 8GB（由 `spark.broadcast.blockSize` 控制），过大会 OOM | 超过 1GB 考虑用分布式缓存（如 Redis、Alluxio）       |
| **广播后不能修改**​          | `.value` 返回的是只读引用，修改无效                             | 需要更新时：`unpersist()` → 重新 `broadcast()` |
| **不要在 Driver 端频繁创建**​ | 每次 `broadcast()` 都会触发一次分发                          | 一个变量只广播一次，多处复用                         |
| **序列化性能**​            | 广播变量会被序列化，复杂对象序列化慢                                 | 尽量广播简单结构（Map、Set、数组）                   |
| **与闭包变量的混淆**​         | 如果变量很小（< 10KB），直接闭包捕获可能更快                          | 小变量无需广播，广播有管理开销                        |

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

```plain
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
