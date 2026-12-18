# 1、引入

Spark 的累加器（Accumulator）和广播变量（Broadcast Variable），是 Spark 提供的两种特殊的共享变量机制。

理解它们之前，最重要的是先搞清楚一个问题：

## 1.1 为什么 Spark 需要共享变量？

### 普通程序中，变量可以直接共享

假设我们使用 C# 或 Python 编写一个普通的单机程序：

```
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

这就引出了两个需求：

- 累加器：Executor 处理数据时，如何将统计信息汇总给 Driver？

- 广播变量：Driver 如何高效地把一份大型只读数据提供给多个 Executor？

我们按照「问题产生 → 为什么需要 → 工作原理 → 代码示例 → 使用场景」的顺序讲。

# 2、累加器

假设我们正在处理一个包含一亿条记录的 RDD。

我们希望统计：

- 有多少条记录格式错误？

- 有多少条记录被过滤？

- 有多少条记录处理成功？

通过spark执行必然会出现多个Task，**累加器允许多个 Task 对同一个逻辑变量贡献增量**，Spark 再将这些增量汇总，使 Driver 能够读取最终结果。

```scala
// Driver 创建累加器
val invalidCount = sc.longAccumulator("InvalidRecords")

val data = Seq("100", "200", "abc", "300", "xyz")

val rdd = sc.parallelize(data, 2)

val result = rdd
  .map { value =>
    if (value.forall(_.isDigit) && value.nonEmpty) {
      Some(value.toInt)
    } else {
      invalidCount.add(1L)
      None
    }
  }
  .filter(_.isDefined)
  .map(_.get)
  .collect()

println(result.toList)
// List(100, 200, 300)

println(invalidCount.value)
// 2
```

各 Task 的增量由 Spark 汇总

```mermaid
flowchart TD
    T1["<b>Task 1</b><br/>abc → add(1)"]
    T2["<b>Task 2</b><br/>xyz → add(1)"]
    D["<b>Driver</b><br/>累加器 = 2"]

    T1 --> D
    T2 --> D

    classDef driver fill:#d5f5e3,stroke:#27ae60,stroke-width:2px,color:#1e8449
    class D driver
    class T1,T2 task
```

# 3、广播变量

# 基于分区进行操作

# 与外部程序间的管道

# 数值RDD的操作

## 
