---
title: "【Hadoop02】详解HDFS中NameNode的工作机制与元数据管理：从持久化到恢复"
date: 2026-12-03T18:28:11+08:00
draft: false
tags: ["Hadoop", "HDFS", "NameNode", "FSImage", "Edits", "Checkpoint"]
categories: ["Hadoop"]
description: "梳理 NameNode 的元数据组织与管理机制，涵盖命名空间与块映射、FSImage 和 Edits 持久化、SecondaryNameNode 检查点合并，以及重启恢复、安全模式和异常故障恢复。"
---

# 1、前情提要

这篇文章 [【Hadoop01】HDFS 读写过程：从副本放置到 Pipeline 与数据校验](https://eleanora-lyh.github.io/MyLearningNotes/posts/hadoop/hdfs%E8%AF%BB%E5%86%99%E8%BF%87%E7%A8%8B/) 中，我们从宏观的视角描述了Client是如何通过NameNode和DataNode之间交互把数据成功写入的。还没有深入探究写入数据之后NameNode、DataNode之间是如何维护数据的，这篇文章先看一下NameNode是如何维护相关元数据的。

HDFS 集群主要由**一个负责管理元数据的 NameNode** 和**多个负责保存实际数据的 DataNode** 构成：

| 守护进程       | 保存内容                                                                 | 例如，HDFS 中有文件`/data/orders.csv`                                                                                             |
| ---------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| 多个DataNode | 实际数据：文件切分后的 Block<br/>DataNode02：blk_101<br/>DataNode03：blk_102<br/> | DataNode01：blk_101、blk_102                                                                                                 |
| 一个NameNode | 元数据：文件名、目录结构、权限、文件由哪些 Block 组成等                                      | /data/orders.csv<br/>├── owner = user1<br/>├── permission = rw-r--<br/>├── replication<br/>└── blocks = [blk_101, blk_ = 3 |

**问题是：如果 NameNode 只把元数据放在内存中，一旦进程重启，文件和目录信息不就全部丢失了吗？**

——所以NameNode 会把 HDFS 元数据同时维护在内存和磁盘中，并在重启或故障后恢复这些元数据

> 后面会详细展开NameNode 如何通过“内存命名空间 + FSImage 全量快照 + Edits 增量日志 + Checkpoint 定期合并”来维护和恢复 HDFS 元数据；
> 
> 在 Hadoop 3 的 HA 架构中，又进一步通过 Active/Standby NameNode、JournalNode、ZooKeeper 和 ZKFailoverController 消除单 NameNode 故障带来的服务中断。在【4、Hadoop 3 HA 架构下有什么不同】中会详细展开

整篇文章的脉络如下：

```plain
2、认识相关的守护进程 NameNode DataNode SecondaryNameNode等
3、NameNode 如何持久化和恢复 HDFS 元数据
    3.1+3.2：认识并创建 NameNode
    3.3：认识持久化载体，并理解正常运行时如何保存元数据修改
    3.4：长期运行时通过定期 Checkpoint 合并Edits
    3.5：正常重启恢复元数据
    3.6：异常故障恢复元数据
    3.7：Hadoop 3 HA 升级方案
4、Hadoop 3 HA 架构下有什么不同
5、查看元数据和配置工具
```

# 2、Daemon（守护进程）

Daemon（守护进程）​ 就是在**后台持续运行、不直接跟用户交互**、专门负责一类职责的程序。

在 HDFS 里，NameNode、DataNode、SecondaryNameNode、ResourceManager、NodeManager、JobHistoryServer 都是 daemon 守护进程角色，本文章只涉及到HDFS层的三个守护进程：

- **NameNode daemon**：专职**元数据管理**（目录树、文件→块映射）
- **DataNode daemon**：专职**数据块存储**
- **SecondaryNameNode daemon**：专职**检查点合并**

> 它们启动后就在那一直跑着，等着别人来请求，自己不会退出。

## 2.1 单个守护进程的启停（xx --daemon start Target）

daemon就是守护进程的英文，当想**精确单独管理**某台机器上的某个守护进程时，就可以使用相关的带有`daemon`关键字的命令。

**在哪台机器执行，就启停哪台机器上的那个进程**，不会走 SSH 远程分发控制其他机器的进程。

> 下表中把 `start` 换成 `stop` 就是停止。

| 层次划分          | 组件                | Hadoop 2.x 写法                                 | Hadoop 3.x 写法（推荐）                       |
| ------------- | ----------------- | --------------------------------------------- | --------------------------------------- |
| HDFS层         | NameNode          | `hadoop-daemon.sh start namenode`             | `hdfs --daemon start namenode`          |
| HDFS层         | DataNode          | `hadoop-daemon.sh start datanode`             | `hdfs --daemon start datanode`          |
| HDFS层         | SecondaryNameNode | `hadoop-daemon.sh start secondarynamenode`    | `hdfs --daemon start secondarynamenode` |
| Yarn层         | ResourceManager   | `yarn-daemon.sh start resourcemanager`        | `yarn --daemon start resourcemanager`   |
| Yarn层         | NodeManager       | `yarn-daemon.sh start nodemanager`            | `yarn --daemon start nodemanager`       |
| 跑MapReduce时需要 | JobHistoryServer  | `mr-jobhistory-daemon.sh start historyserver` | `yarn --daemon start historyserver`     |

守护进程启动成功后，系统里会多一个对应的常驻 Java 进程，可以使用`jps命令`在对应的机器上查看进程状态

```bash
[hadoop@node1 ~]$ jps
4608 NameNode
5063 SecondaryNameNode
5421 NodeManager
5789 Jps
5294 ResourceManager
```

## 2.2 HDFS、YARN 守护进程的分层启停（start-xx.sh）

分层启停本质上就是将启动的命令划分为hdf层（namenode、datanode、secondarynamenode）、yarn层（ResourceManagerNodeManager），然后通过事先写好的脚本封装相关进程的启动命令。

这样hdf层只需要一个命令（本质就是个脚本），而不需要`hdfs --daemon start xx`这样分三次启动namenode、datanode、secondarynamenode了。

使用方法如下：

**只能在 NameNode 所在节点执行：HDFS 层** 拉起 NameNode + 所有 DataNode + SecondaryNameNode

```bash
$HADOOP_HOME/sbin/start-dfs.sh
$HADOOP_HOME/sbin/stop-dfs.sh
```

**只能在 ResourceManager 所在节点执行：YARN 层**  拉起 ResourceManager + 所有 NodeManager

```bash
$HADOOP_HOME/sbin/start-yarn.sh    
$HADOOP_HOME/sbin/stop-yarn.sh
```

跑 MapReduce 需要同时启动 JobHistoryServer（这里只有一行命令就不需要封装，还是用单进程启动方式）

```bash
# Hadoop 2.x
mr-jobhistory-daemon.sh start historyserver
# Hadoop 3.x
yarn --daemon start historyserver
```

---

## 2.3 跨节点启停的原理（start-xx.sh）

这时你肯定有疑问：为什么 `start-dfs.sh`和`start-dfs.sh`可以启动其他机器上的进程，`hdfs --daemon start namenode`就无法启动其他机器上的进程？

- 因为`--daemon`是**单点的执行器**，在**当前这台机器**直接起一个 JVM，所以只对当前节点生效。

- `start-dfs.sh`和`start-dfs.sh`是**带分发能力的总控脚本**，**当前节点做调度**，通过 SSH 让整个 HDFS 集群的**其他节点各自**执行 `--daemon`命令，所以可以对整个 HDFS 集群生效（分发这一步**靠 SSH 实现的**）。

看一下总控脚本`start-dfs.sh`的源码就很清楚了：

```bash
# 1. 先从配置里问出 NameNode 在哪几台
NAMENODES=$("${HADOOP_HDFS_HOME}/bin/hdfs" getconf -namenodes)
echo "Starting namenodes on [${NAMENODES}]"
"${HADOOP_HDFS_HOME}/bin/hdfs" \
  --workers \
  --config "${HADOOP_CONF_DIR}" \
  --hostnames "${NAMENODES}" \
  --daemon start namenode          # ← 注意这里！启动namenode的底层还是使用 --daemon

# 2. DataNode 直接用 workers 文件里的机器列表
echo "Starting datanodes"
"${HADOOP_HDFS_HOME}/bin/hdfs" \
  --workers \
  --config "${HADOOP_CONF_DIR}" \
  --daemon start datanode          # ← 启动datanode的底层还是使用同样是 --daemon

# 3. SecondaryNameNode 也是先 getconf 问出来再分发
SECONDARY_NAMENODES=$("${HADOOP_HDFS_HOME}/bin/hdfs" getconf -secondarynamenodes)
"${HADOOP_HDFS_HOME}/bin/hdfs" \
  --workers --hostnames "${SECONDARY_NAMENODES}" \
  --daemon start secondarynamenode
```

**关键在 `--workers` 这个参数**：它一加上，`hdfs` 命令就不再是“只管本机”，而是会**遍历 `workers` 文件里的每一行主机名，SSH 登进去，在远端再执行一次 `--daemon start xxx`**。

```plain
你在 node1 start-dfs.sh
   │
   ├─ 本机执行：hdfs --daemon start namenode            （node1 自己起 NameNode）
   │
   ├─ 读 workers = [node1, node2, node3]  （$HADOOP_HOME/etc/hadoop/workers 一行一个主机名，决定 DataNode 和 NodeManager 起在哪些机器）
   │     └─ ssh node1 "hdfs --daemon start datanode"    （远端起 DataNode）
   │     └─ ssh node2 "hdfs --daemon start datanode"
   │     └─ ssh node3 "hdfs --daemon start datanode"
   │
   └─ getconf 问出 SecondaryNameNode 在 node3
         └─ ssh node3 "hdfs --daemon start secondarynamenode"
```

所以实现分层启动的必要条件可以总结为：

1. **SSH 免密**：主节点要能 `ssh node2` 不输密码，否则脚本卡在密码提示上
2. **`workers` 文件**（老版本叫 `slaves`）：`$HADOOP_HOME/etc/hadoop/workers` 一行一个主机名，决定 DataNode 和 NodeManager 起在哪些机器
3. **各节点 Hadoop 装在同一路径、配置一致**：因为 SSH 过去执行的是 `$HADOOP_HOME/bin/hdfs`，路径不对就 `command not found`
4. **`JAVA_HOME` 等环境变量能在远端 shell 里拿到**：通常靠 `hadoop-env.sh` 里显式 export

# 3、NameNode 如何持久化和恢复 HDFS 元数据

在 HDFS 的架构中，NameNode 是整个文件系统的**管理中枢**，要理解后续所有的持久化、Checkpoint 和故障恢复机制，首先必须搞清楚 NameNode 到底管理着什么数据，以及它是如何组织这些数据的。

## 3.1 NameNode 管理哪些元数据

在 HDFS（以及类似的分布式文件系统）中，**NameNode 的元数据**实际上由**两大部分：命名空间+块映射** 构成：

- **命名空间（Namespace）**：是文件系统级别的抽象，描述的是 **“文件是什么、长什么样”**，它由客户端操作（创建、删除、重命名）决定，并且持久化到磁盘（保存在 fsimage 和 edits 中）。具体来说包含：
  
  - 文件系统目录树（Namespace 的核心）：所有目录、文件的层级结构
  
  - 文件与数据块的映射：（File → Blocks）每个文件被切成哪些 Block（Block ID 列表）以及每个 Block 的大小和副本因子（这里呼应了上一篇文章中客户端请求读取数据的第一步：获取一批Block ID 列表）
  
  - 文件属性：附着在文件/目录上的权限、修改时间、访问时间、配额等

- **块映射关系**：（Block → DataNodes）数据块与 DataNode 的映射

> NameNode本质上是不存储任何实际的文件数据，具体的文件数据由 DataNode 存储（下一篇文章会讲DataNode是如何实现存储的）。
> 
> 作者的联想：这里就很像是C语言指针和数据库索引——它们都是都是利用了**元数据与数据分离**的设计思想，记录文件的存储位置，而具体的存储是其他部分来实现的。

**命名空间Namespace**：存储的文件基本信息只有文件增删改时才会变化（频率相对较低），所以可以持久化到磁盘的 fsimage + edits。

**块映射关系**：存储的块 → DataNode 的物理位置映射，会因为 DataNode 加入/离开、块损坏、副本复制发生变化，因此不持久化到 fsimage + edits，而是在 NameNode 启动后，由 DataNode 通过块报告（Block Report）**动态重建，并在运行期间持续维护在内存中**。它不是 INode 目录树，二者的关联详见 3.1.3。

### 3.1.1 为什么 NameNode 不存储文件数据？

HDFS 的设计思想是**元数据与数据分离**：

- **NameNode 负责「记账」**：记录文件在哪里、由哪些块组成、块在哪些机器上。
- **DataNode 负责「干活」**：实际存储块数据，并执行客户端的读写请求。

**从模式角度看**，NameNode 扮演的正是代理（Proxy）的角色，客户端通过它间接访问底层数据节点。

当客户端需要读取一个文件时，流程如下：

1. 客户端向 NameNode 请求文件 `/data/file.txt` 的块位置信息。
2. NameNode 在内存中查找该文件的 Block 列表，并返回每个 Block 副本所在的 DataNode 地址（按网络拓扑距离排序）。
3. 客户端直接与最近的 DataNode 建立连接，读取实际的数据块。

这种分离架构让 NameNode 可以轻装上阵，专注于元数据的管理，而数据流的传输不经过 NameNode，避免了 NameNode 成为网络瓶颈。 

### 3.1.2 为什么 NameNode 会把 HDFS 元数据同时维护在内存和磁盘中

NameNode 的所有元数据操作都在内存中完成，这带来了极高的性能，但也引出了一个致命的问题：**内存是易失的**。如果 NameNode 进程崩溃或机器断电，内存中的所有元数据将全部丢失，整个 HDFS 集群将变得无法使用（因为元数据与数据分离，客户端不知道文件在哪里）。

所以**NameNode 必须将元数据的命名空间持久化到磁盘**。

同时为了提供极高的吞吐量和低延迟，**NameNode 又必须将完整的元数据加载到内存中**。这样客户端查询文件位置或创建目录时，NameNode 可以直接在内存中完成操作，响应时间在毫秒级。

**综上，为了保证元数据的一致性，同时在读取时提供极高的吞吐量和低延迟，NameNode 会把 HDFS 元数据同时维护在内存和磁盘中**，并在重启或故障后恢复这些元数据。

### 3.1.3 内存中的命名空间和块映射如何协作处理读取请求？

上面讲到元数据由**命名空间和块映射**两部分构成。需要注意：**命名空间既常驻内存，也通过 FSImage/Edits 持久化到磁盘；块映射中的 DataNode 位置信息则在内存中动态维护**。处理请求时，二者不是“一个在磁盘、一个在内存”地配合，而是直接在内存中关联。

NameNode 启动时会加载磁盘上的 `FSImage`，并重放 `Edits`，在内存中恢复命名空间（完整流程见 3.5.1）。恢复后，整个命名空间以一棵 INode（索引节点）树的形式常驻内存；DataNode 的块报告则通过定期发送的块报告补充块位置信息。两部分元数据分属不同的内存结构，通过 **Block ID** 关联：

- **命名空间**​ → 以一棵 **INode（索引节点）树**​ 的形式存储：
  - **INodeDirectory**：代表目录，包含子目录和文件的引用，形成树状层级。
  - **INodeFile**：代表文件，记录文件的副本数、块大小、权限等属性，以及该文件包含的 **Block ID 列表**。
- **块映射**​ → 以 **BlockInfo**​ 的形式存储在 BlockManager 的 `blocksMap` 中，记录每个块的基本信息（大小、生成戳），并通过引用维护该块对应的 DataNode 列表（即块到 DataNode 的映射）。

以内存中的 `/data/users.csv` 为例，上述过程可以抽象为：

```plain
INodeDirectory（根目录 /）
    │
    ├── INodeDirectory（/data）
    │       │
    │       └── INodeFile（/data/users.csv）
    │               │
    │               ├── 文件属性（权限、副本数...）
    │               │
    │               └── Block ID 列表：[blk_101, blk_102]
    │                         │
    │                         │  （块映射：通过 Block ID 关联，BlockInfo不在树上）
    │                         ▼
    │               ┌─────────────────────┐
    │               │   BlockInfo         │
    │               │  - 块大小、生成戳     │
    │               │  - DataNode 列表    │
    │               │   （动态维护）        │
    │               └─────────────────────┘
    │
    └── INodeDirectory（/logs）
```

这种设计使得 NameNode 可以在内存中完成客户端请求。例如，执行 `hdfs dfs -ls /data` 时，NameNode 沿目录树查找并返回目录项和文件属性，通常不需要查询块位置；读取 `/data/users.csv` 的内容时，才需要结合文件的 Block 列表与块映射，返回相应的 DataNode 地址。

> 作者的联想：这和数据库将索引结构**缓存在内存中以加速查询**的思路异曲同工——都是用内存换时间。
> 
> 只不过数据库索引通常用 B+ 树来组织以实现高效的范围查询，而 NameNode 的 INode 本质是一棵**普通的树/前缀树(Trie)** 反映路径层级的目录树，查找时沿着路径逐级向下，复杂度与目录深度相关。两者的数据结构不同，但“**内存驻留 + 高效数据结构加速查找**”的设计思路是一致的。

补充：正因为所有命名空间元数据都常驻内存，NameNode 的堆内存大小直接决定了 HDFS 能容纳的文件总数——每个文件或目录对象约占 150~200 字节，这也是 HDFS 不适合存储海量小文件的核心原因（相同的数据体量下，如果小文件多就意味着NameNode需要记录的元数据会更多）。

---

上面说到NameNode的元数据在磁盘和内存中都有存储，这节讲的是在**内存中**元数据的命名空间和块映射是如何协同的。下面看**NameNode 是如何把fsimage和edits持久化到磁盘的？又是如何将磁盘数据恢复元数据？**

## 3.2 起点：刚搭建集群时格式化并启动 NameNode

### 3.2.1 为什么第一次搭建集群需要格式化 NameNode？

第一次搭建 HDFS 集群时 NameNode 还没有自己的元数据存储目录，因此需要先执行格式化来初始化一个新的 HDFS 命名空间和元数据存储结构（INode树）。

### 3.2.2 格式化步骤

这是所有流程的起点，当管理员第一次执行`hdfs namenode -format`，其底层执行的是 `NameNode` 类的 `format` 方法，核心动作只有一件：在 dfs.namenode.name.dir 配置的目录里，初始化一套“空白但合法”的元数据。

**1、创建目录结构**

```plain
${dfs.namenode.name.dir}/
├── current/
│   ├── VERSION
│   ├── fsimage_0000000000000000000
│   ├── fsimage_0000000000000000000.md5
│   ├── seen_txid
│   └── in_use.lock
└── image/  （fsimage 的另一个硬链接/副本，用于启动时快速加载，）
    └── fsimage_0000000000000000000
```

**2、`VERSION` 文件**

```plain
# Thu Jan 01 00:00:00 CST 2026
namespaceID=123456789（命名空间唯一标识，NameNode 每次格式化都会生成新的）
clusterID=CID-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx（集群唯一标识，DataNode 靠它判断“我属于哪个集群”）
blockpoolID=BP-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx（块池 ID，HA 和多命名空间时用于区分不同 NN 的块）
storageType=NAME_NODE
layoutVersion=-65（元数据文件格式的版本号，升级时才会变）
```

**3、`fsimage_0000000000000000000` 文件**

- 一个**空的命名空间**：只有根目录 `/`，没有任何用户文件
- 事务 ID 为 `0`，表示“从零开始”
- 附带 `.md5` 校验文件，防止镜像损坏

**4、`seen_txid` 文件**

- 记录**下一个待写入的 edits 事务 ID**
- 格式化后内容是 `0`，表示“还没有任何编辑日志”

**5、`in_use.lock` 文件**

- 防止**同一目录被多个 NameNode 进程同时加载**
- 启动时创建，正常退出时删除；如果异常退出，重启时会检查并提示

这不是在格式化 DataNode 上的磁盘，也不是创建用户文件。它主要是在告诉 NameNode：从现在开始，你负责管理一个新的 HDFS 命名空间。

### 3.2.3 为什么已经投入使用的集群不能随意重新格式化 NameNode？

总结：**已经投入使用的集群不能随意重新格式化 NameNode**，否则可能产生新的 cluster ID、namespace ID 等信息，导致原来的 DataNode 无法与这个 NameNode 正常匹配。

DataNode 在启动（文章中第二部分有守护进程启停命令）并加入集群时会进行身份校验；**客户端读取时，通常使用的是早已启动、正常提供服务的 DataNode。**

链路 1：正常启动

```text
启动集群
  ↓
DataNode 启动，与 NameNode 握手
  → 从 NameNode 获取集群信息：clusterID = CID-OLD
  → DataNode读取本地 VERSION：clusterID = CID-OLD
  → DataNode 自己比较两者（本地信息与 NameNode 返回的信息）是否一致          ┐
  → 一致则通过；不一致则报错                                              ┘ 身份校验
  → 继续完成初始化、向 NameNode 注册
  → 汇报 Block，正常提供服务
```

链路 2：重新格式化后

```text
管理员执行 hdfs namenode -format
  → NameNode 生成新 clusterID = CID-NEW

DataNode 启动，与 NameNode 握手
  → 从 NameNode 获取集群信息：clusterID = CID-OLD
  → DataNode读取本地 VERSION：clusterID = CID-OLD
  → DataNode 自己比较两者（本地信息与 NameNode 返回的信息）是否一致
  → ❌ 不一致，日志报 IncompatibleClusterIDs
  → DataNode 进程退出或拒绝服务
```

结果

- DataNode **无法向新的 NameNode 注册**
- 原有数据块虽然还在磁盘上，但 NameNode 中原来的“文件路径 → Block 列表”等关系丢失；同时，新旧集群身份不匹配，旧 DataNode 也无法正常加入。（仅让 clusterID 一致，也不能恢复这些关系）
- 如果强行让 DataNode 重新注册（比如删掉 DataNode 的 `current` 目录），当前DataNode对应的数据块会被**全部清空**（其他DataNode还有副本，所以**不要通过删除 `current` 或手改 clusterID 来“修复”格式化问题；应优先寻找并恢复原 NameNode 元数据备份**）

## 3.3 正常运行：NameNode 如何持久化元数据修改

这里讨论的是**已经启动完成、退出安全模式、正在正常提供服务的 NameNode**，此时最新命名空间已经在内存中。启动时如何恢复内存状态，留到 3.5.1展开。

面对客户端发起**修改请求**（修改文件/目录的结构、属性或文件到块的关系）时，**NameNode 如何保证这些修改不会因进程重启而丢失？** 以下先以非 HA 架构为例，HA 架构留到第4小节展开。

### 3.3.1 持久化的载体：FSImage、Edits 与 TxID将元数据从磁盘加载到内存

| 载体/概念               | 保存或表示什么                                         | 何时变化                                         |
| ------------------- | ----------------------------------------------- | -------------------------------------------- |
| **命名空间INode 树**（内存） | 当前的目录树、文件/目录属性、文件到 Block 的映射                    | 正常处理元数据修改请求时更新                               |
| **FSImage**（磁盘）     | 截至某个事务 ID 的完整命名空间快照（不包含 Block → DataNode 的副本位置） | 格式化时生成初始镜像，之后通过 Checkpoint 等过程生成新镜像，不随每次请求改写 |
| **Edits**（磁盘）       | 对命名空间的增量修改记录，例如创建目录、删除文件、修改权限                   | 运行期间持续追加到当前日志段 `edits_inprogress_<起始TxID>`   |
| **TxID（事务 ID）**     | 标识命名空间编辑事务的递增序号，用于确定快照边界与日志重放顺序                 | 每记录一个编辑事务时递增；一次客户端请求不一定只对应一个事务               |

串起来：NameNode启动时会从磁盘的FSImage+Edits恢复最新的命名空间，并以INode 树的形式将其保存到内存（具体过程详见3.5.1）

- 假设此时磁盘的FSImage是`fsimage_1000` 表示快照已经包含截至 TxID 1000 的命名空间状态；

- 若此后已持久化的连续 Edits 记录到了 TxID 1200

- 那么TxID 1200 时的命名空间（INode 树）
  
  = 加载 fsimage_1000 后的状态 + 按顺序重放 TxID 1001～1200 的 Edits

这里的“+”表示**将日志操作应用到内存中的命名空间**，不是直接拼接两个文件。

--- 

你可能会有疑问：如果 NameNode 宕机，内存中的 INode 树丢了，岂不是只剩 fsimage（可能很旧）+ edits？

——是的，但数据不会丢。因为：

- edits 是**实时追加写**的，每条操作都落盘（可以配置同步写入磁盘），所以最多丢失几秒的操作（取决于刷盘策略）。
- 重启时，NameNode 会加载 fsimage + **回放所有未合并的 edits**，恢复到宕机前的状态。

> 也就是说**持久化不等于立即生成最新的 fsimage**，但只要fsimage和此后的完整、连续edits日志都可靠保存，即使 FSImage 较旧也能恢复出后续状态。

### 3.3.2 一次元数据修改请求如何被保存？

此时命名空间已经完整地以INode树的形式常驻在内存中，客户端执行 `hdfs dfs -mkdir /test` 后，核心流程如下：

1. **检查请求**：NameNode 校验权限、路径等条件，确认操作可以执行。
2. **更新内存并记录事务**：更新内存目录树（在内存中的目录树新增 `/test`），同时为对应的编辑事务分配 TxID，将操作追加到 Edits 日志缓冲区。
3. **同步日志**：将包含该事务的日志缓冲数据刷新并同步到持久化存储中的 `edits_inprogress_*`。仅写入内存缓冲区不等于持久化完成。
4. **返回成功**：只有在对应事务完成日志同步后，NameNode 才向客户端确认操作成功。日志同步失败时，不能把该请求作为成功操作确认。

```plain
客户端：mkdir /test
       ↓
NameNode：检查请求
       ↓
更新内存目录树 + 追加 Edits 事务
       ↓
Edits 同步到持久化存储
       ↓
向客户端返回成功

本次请求不改写 FSImage，也不重新加载 FSImage/Edits。
```

因此，即使返回成功后 NameNode 进程退出，只要磁盘元数据完好，重启时仍能通过 FSImage + Edits 恢复出 `/test`。

对应的**客户端没有收到成功响应，也不能直接断定操作一定未生效**：可能日志已经持久化，只是响应未能送达。

### 3.3.3 为什么不每次修改都直接更新 FSImage？

FSImage 是完整命名空间的序列化镜像，若每次创建目录或修改权限都重新生成完整镜像，开销过大。

因此，运行时采用“**更新内存的INode树 + 顺序追加 Edits**”保存修改，再通过下一节的 Checkpoint 将累计修改合并成新的 FSImage。

## 3.4 长期运行：为什么需要 Checkpoint

看完3.3后你会发现：**如果NameNode 一直把操作追加到 Edits，则Edits日志会不断追加，文件越来越大**，进而产生两个问题：

1. **重启恢复慢**：NameNode 重启时，需要将最新的 FSImage 加载到内存，然后**重放(Replay)​** 该 FSImage 之后产生的所有 Edits 日志。如果 Edits 积累了几个月，重放过程可能需要几十分钟甚至数小时，严重影响服务恢复时间。
2. **日志膨胀**：Edits 文件会占用大量磁盘空间，且不利于管理。

为了解决这个问题，HDFS 引入了 **Checkpoint(检查点)​** 机制，并引入了**触发 Checkpoint 的条件**（满足其一即触发）：

- `dfs.namenode.checkpoint.period`：两次 Checkpoint 的时间间隔，默认 1 小时。
- `dfs.namenode.checkpoint.txns`：自上次 Checkpoint 以来累计的编辑事务数量，默认 100 万条。这些事务已经在 NameNode 内存中执行，只是尚未合并进新的 FSImage。

通过 Checkpoint，NameNode 的 Edits 日志始终保持在一个较小的规模，重启时只需加载最新的 FSImage 并重放少量最近的 Edits，极大缩短了恢复时间。

假设当前文件为：

```plain
fsimage_1000
edits_1001-1000000
```

这意味着：

- FSImage 包含 TxID 1～1000；
- Edits 包含 TxID 1001～1000000；
- NameNode 重启时需要重放接近 100 万条日志。

执行 Checkpoint 后：

```plain
fsimage_1000000
edits_inprogress_1000001
```

此后 NameNode 重启，只需要加载较新的 FSImage，并重放少量后续 Edits。

### 非 HA 架构中的步骤

在非 HA 架构中，这个任务由 `SecondaryNameNode` 完成：

1. **询问状态**：SecondaryNameNode 定期向 NameNode 询问是否需要执行 Checkpoint（通常通过检查 Edits 条数或时间间隔）。
2. **滚动日志**：NameNode 结束当前的 edit log segment `edits_inprogress_*`，将其滚动为已完成（如 `edits_0000001-000000N`），并创建一个新的 `edits_inprogress_*` 文件继续接收新请求。
3. **拉取数据**：SecondaryNameNode 从 NameNode 拉取最新的 FSImage 和 刚刚滚动（已经结束）的 Edits 文件。
4. **合并**：SecondaryNameNode 将 FSImage 加载到内存，然后按 transaction ID逐条重放 Edits 日志，生成一个新的合并后的 FSImage（`fsimage.ckpt_*`）。
5. **推送回写**：SecondaryNameNode 将新的 FSImage 推送给 NameNode，NameNode 校验并安装新的 FSImage。

> 需要注意，虽然名字带了NameNode，但**Secondary NameNode不是备用 NameNode，而是 Checkpoint 执行节点。**

## 3.5 正常重启：NameNode 如何恢复元数据

3.3 讲的是运行时如何通过 Edits 保存新修改，3.4 讲的是如何通过 Checkpoint 生成较新的 FSImage。本节切换到另一个场景：**NameNode 进程已经停止，内存内容已经消失，但磁盘上的元数据完整，重新启动后如何恢复服务？**

需要恢复的内容如下：

| 需要恢复的内容                          | 恢复来源                                        |
| -------------------------------- | ------------------------------------------- |
| **命名空间**：目录树、文件/目录属性、文件 → Blocks | 磁盘上的 FSImage + 后续连续的 Edits                  |
| **块映射中的副本位置**：Block → DataNodes  | DataNode 上报的 Block Report，而不是 FSImage/Edits |

NameNode 启动后，要经历以下阶段才能拥有**完整可用的元数据**：

1. **恢复命名空间状态**：加载 FSImage 并重放 Edits​ → 得到最新命名空间状态（文件树 + 文件到块的映射）。
2. **在启动安全模式（Safemode）下等待块报告**：限制命名空间修改，等待块位置信息达到可用条件。
3. **恢复块映射**：各个 DataNode 向 NameNode 汇报自己持有的块列表（块报告Block Report）。NameNode 根据块报告，将每个块与实际的 DataNode 地址关联起来，形成完整的**块映射表**。
4. **满足条件后退出安全模式**：允许正常的命名空间修改和数据写入；块映射在运行中仍会继续补充和更新。

所以，**恢复命名空间不等于已经恢复所有文件的可读性**：列目录等操作依赖命名空间，读取文件内容还需要相应的块位置。

---

### 3.5.1 命名空间状态的恢复 {#namespace-recovery}

FSImage、Edits 与 TxID 的含义已在 3.3.1 介绍，这里不再重复定义，而是说明**启动时如何利用它们重建内存中的命名空间**。

假设最新可用快照为 `fsimage_1000`，后续完整、连续的日志覆盖到 TxID 1200，恢复流程如下。

**1、找到最新的 FSImage**

选择最新且校验有效的 `fsimage_1000`，以它作为恢复基准；后续只需重放 TxID 大于 1000 的日志，已经包含在快照中的事务不再重复应用。

**2、把 FSImage 加载到内存**

NameNode 将磁盘上的 FSImage 文件读入内存，解析成内存中的数据结构。

加载完成后，内存中会重建出和快照时刻完全一致的文件系统树，举例如下

```plain
/
├── data
│   ├── users.csv
│   └── orders.csv
└── logs
    └── old.log
```

这代表在 TxID 1000 时，HDFS 的根目录下有 `data` 和 `logs` 两个子目录，`data` 下有 `users.csv` 和 `orders.csv`（**此时内存状态是“过去”的**——它只反映到 TxID 1000，之后的修改还没体现）

**3、重放 FSImage 之后的 Edits**

磁盘上可能存在 `edits_1001-1200` 这样的文件，它记录了从 TxID 1001 到 1200 的所有元数据操作（共 200 个）。

NameNode 会严格按照事务 ID 的顺序，将日志中的操作**重新执行一遍**，应用到内存中的目录树上。

```plain
TxID 1001：创建 /data/products.csv → 内存中 data 目录下新增该文件。
TxID 1002：删除 /logs/old.log → 内存中 logs 目录下的 old.log 被移除。
TxID 1003：修改 /data/users.csv 权限 → 更新该文件的权限属性。
...
TxID 1200：重命名某个文件
```

重放结束后，内存中的目录树就**精确恢复到 TxID 1200 时的状态**，也就是最新的命名空间状态。此时 NameNode 拥有了完整的、最新的命名空间状态。

**4、为后续修改准备新的日志段**

在这个非 HA 示例中，NameNode 恢复并衔接日志后，会打开新的 `edits_inprogress_*` 日志段，用于后续编辑事务。**重放历史日志不是接收新的客户端修改请求，也不会把每条历史操作重新追加为新事务**；启动安全模式期间，普通客户端的命名空间修改受到限制。

若最后恢复到 TxID 1200，新日志段可简写为 `edits_inprogress_1201`。日志段开始等内部编辑记录也可能占用 TxID，因此不能断言下一次用户请求的事务 ID 一定是 1201。旧日志是否清理取决于 Checkpoint 和日志保留策略，不能仅因已加载到内存就删除。

整体流程可以总结如下：

```plain
fsimage_1000
       │
       ▼
加载到内存  → 得到 TxID 1000 时的目录树
       │
       ▼
重放 edits_1001-1200  → 依次应用 200 个操作
       │
       ▼
获得 TxID 1200 时的完整命名空间状态（最新状态）
       │
       ▼
打开 edits_inprogress_1201  → 为后续编辑事务准备日志段
```

### 3.5.2 启动安全模式：保护恢复中的元数据

NameNode 启动时会处于安全模式（Safemode），而不是由第一次客户端请求触发恢复。命名空间加载后，NameNode 仍需等待足够的块报告；在此期间，普通客户端的创建、删除等修改操作被限制，以避免在块状态尚不充分时进行不安全的修改。安全模式不是“所有请求都不可用”，也不表示 NameNode 对所有块的位置都一无所知。

### 3.5.3 块映射的恢复

FSImage 可以告诉 NameNode：`/data/orders.csv 使用了 blk_101、blk_102`，但由于可能发生如下事件，Block 的副本位置就会不停变化：

- DataNode 可能宕机；

- 磁盘可能损坏；

- Balancer 可能移动 Block；

- NameNode 可能创建新副本；

- 某些副本可能被删除。

**所以 HDFS 不把这些副本位置作为 FSImage/Edits 中的恢复依据，而是通过 DataNode 的报告动态重建**。并非位置信息在技术上“无法写入磁盘”，而是启动时需要以实际块报告为准，具体步骤如下：

**1、DataNode 启动并向 NameNode 注册**

DataNode 启动时，会通过 RPC 向 NameNode 发送注册请求，携带存储ID、数据端口、HTTP 端口、磁盘容量等信息。NameNode 验证存储ID（若首次注册会分配新的），并将该 DataNode 加入集群成员列表。

**2、DataNode 发送完整 Block Report（块报告）**

注册成功后，DataNode 会立即将本地存储的所有块列表（块ID、生成戳、块大小、状态等）作为**完整块报告**发送给 NameNode。这是启动阶段最关键的一步，因为 NameNode 正是通过它来获知每个块实际存在于哪些节点上。

**3、NameNode 重建块映射块映射**：

NameNode 收到块报告后，会进行以下处理：

- 将报告中的块与内存中命名空间已存在的文件→块映射进行交叉校验，确认块是否属于某个文件；
- 在内存的**块映射表**中，为每个块添加该 DataNode 作为存储位置；
- 检查副本数量：如果某个块的副本数不足，NameNode 会将其加入**复制队列**，稍后安排其他 DataNode 复制该块；如果副本数超出配置，则安排删除多余副本；
- 标记无效或损坏的块（如块ID在命名空间中不存在）。

**4、DataNode 持续通过心跳和增量 Block Report 维护状态**

- **心跳**：DataNode 默认每 3 秒向 NameNode 发送一次心跳，证明自己存活。NameNode 通过心跳回复携带指令（如复制块、删除块）。
- **增量 Block Report**：DataNode 会定期（默认每小时）发送一次完整块报告，同时在新块写入、块删除等事件发生时，立即通过增量报告通知 NameNode，确保块映射实时更新。

### 3.5.4 满足条件后退出安全模式，恢复正常写服务

NameNode 根据已收到的块报告判断是否达到自动退出安全模式的条件。默认配置下，关键条件是 **99.9% 的块达到安全模式所需的最小副本数**，还需满足配置的最小存活 DataNode 数、延长等待期等条件。

退出安全模式意味着可以恢复正常的命名空间修改和数据写入，**不意味着所有块位置都已收齐，或所有块都已达到文件配置的目标副本数**。后续仍会继续接收块报告，并安排必要的副本修复。

### 3.5.5 完整流程图

```plain
NameNode 启动
       │
       ▼
读取存储信息，选择最新有效 FSImage（如 fsimage_1000）
       │
       ▼
加载到内存  → 得到 TxID 1000 时的目录树
       │
       ▼
重放 edits_1001-1200  → 依次应用 200 个操作
       │
       ▼
获得 TxID 1200 时的完整命名空间状态（最新）
       │
       ▼
打开 edits_inprogress_1201  → 为后续编辑事务准备日志段
       │
       ▼
启动安全模式下继续等待块报告（此时命名空间已恢复）
       │
       ▼
NameNode 接收 DataNode 注册与完整块报告 → 重建块映射表
       │
       ▼
达到安全块比例等条件，并经过延长等待期
       │
       ▼
退出安全模式 → 恢复正常读写服务，继续维护块映射与修复副本
```

## 3.6 异常故障：NameNode 损坏后如何恢复

当 NameNode 发生异常时，我们需要根据损坏的程度采取不同的恢复策略。Hadoop 在设计上通过多目录冗余来应对部分故障。

### 情况一：NameNode 进程退出，但磁盘正常

这是最常见的“软故障”，通常由内存溢出、配置错误或人为停止导致。

- **现象**：NameNode 进程不存在，但磁盘上的 FSImage 和 Edits 文件完好无损。
- **恢复步骤**：
  1. 直接执行namenode的启动命令：`hdfs --daemon start namenode`。
  2. NameNode 启动时会自动加载最新的 FSImage，并重放 `edits_inprogress_*` 以及未合并的 Edits 文件，将内存状态恢复到最新，然后重新提供服务。
- **结论**：这是最理想的恢复场景，数据零丢失，服务中断时间仅为重启时间。

### 情况二：单个元数据目录损坏

NameNode 的配置项 `dfs.namenode.name.dir` 支持配置多个目录（用逗号分隔），这些目录会写入相同的数据，实现冗余。例如：`/data1/namenode,/data2/namenode`。

- **现象**：其中一个目录的磁盘损坏或文件丢失，但另一个目录完好。
- **恢复步骤**：
  1. NameNode 启动时会检测所有配置的目录。如果某个目录写入失败，NameNode 会将该目录标记为失效，但**继续在其他完好的目录上运行**，不会因此退出。
  2. 管理员可以在 NameNode 运行期间，将损坏的磁盘更换或修复。
  3. 停止 NameNode，从完好的目录中拷贝完整的元数据文件到修复后的新目录。
  4. 重新启动 NameNode，两个目录恢复同步。
- **结论**：多目录配置提供了容错能力，单点磁盘故障不会导致服务中断。

### 情况三：所有元数据目录都损坏

这是最极端的“硬故障”，例如所有存储元数据的磁盘同时损坏，且没有备份。

- **现象**：NameNode 无法启动，所有 FSImage 和 Edits 文件均丢失或不可读。
- **恢复方案分为两种**：
- **方案 A：从 SecondaryNameNode 恢复（非 HA 架构）**  
  如果集群部署了 SecondaryNameNode，它上面保存了定期推送过去的 FSImage 和部分 Edits。虽然可能不是最新的（最多丢失一个 Checkpoint 周期内的数据），但可以最大程度恢复。
  1. 在 SecondaryNameNode 上找到最新的 `fsimage_*` 和对应的 `edits_*` 文件（通常在 `/dfs/namesecondary` 目录下）。
  2. 将这些文件拷贝到新的 NameNode 的 `dfs.namenode.name.dir` 目录下。
  3. 执行 `hdfs namenode -importCheckpoint` 命令，将 SecondaryNameNode 的元数据导入。
  4. 启动 NameNode。
- **方案 B：从 DataNode 重建（终极手段）**  
  如果连 SecondaryNameNode 的数据也不可用，只能从 DataNode 的块报告中重建元数据。
  1. 格式化一个新的 NameNode：`hdfs namenode -format`。
  2. 启动 NameNode（此时是空的文件系统）。
  3. 启动所有 DataNode。DataNode 启动后会向 NameNode 发送 **块报告（Block Report）**，汇报自己节点上存储了哪些数据块。
  4. NameNode 根据所有 DataNode 的块报告，重新构建出文件与块的映射关系。
     5- **注意**：这种方法会丢失所有目录结构、文件权限和文件名，HDFS 会将所有块重新组合成类似 `/lost+found` 下的文件，需要手动恢复，且无法保证文件内容的顺序和完整性。这是万不得已的兜底方案。

# 4、Hadoop 3 HA 架构下有什么不同

在 Hadoop 2.x/3.x 中，为了解决 NameNode 单点故障（SPOF），引入了  **High Availability (HA) 架构**​。这彻底改变了元数据维护和恢复的方式。

| 环节              | 非 HA 架构                              | Hadoop 3 HA 架构                                                                                       |
| --------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| **角色**​         | 1 个 NameNode + 1 个 SecondaryNameNode | **Active NameNode**​ + **Standby NameNode**​                                                         |
| **Checkpoint**​ | SecondaryNameNode 定期合并               | **Standby NameNode 接管合并**。Standby 定期从 JournalNode 拉取 Edits，与自己的 FSImage 合并，生成新的 FSImage 并推送给 Active。 |
| **Edits 写入**​   | NameNode 写入本地磁盘                      | Active NameNode 将 Edits **同时写入多个 JournalNode**（通常 3 个）。只有超过半数（Quorum）写入成功，才认为写入成功。                   |
| **元数据同步**​      | 无实时同步                                | Standby NameNode 实时读取 JournalNode 中的 Edits，保持内存状态与 Active 几乎同步。                                      |
| **故障切换**​       | 手动恢复，服务长时间中断                         | **自动故障转移**。ZooKeeper 维护 Active 的锁，ZKFC 监控进程健康。Active 故障时，Standby 自动晋升为 Active，服务秒级恢复。                |
| **恢复过程**​       | 需要人工介入，从磁盘或 SecondaryNameNode 恢复     | **无需人工恢复**。Active 故障后，Standby 立即接管，其内存中已近乎实时的元数据，加上 JournalNode 中已持久化的日志，保证了数据不丢失且服务连续。              |

**核心组件作用：**

- **JournalNode (JN)**：轻量级进程，用于 Active 和 Standby 之间同步 Edits 日志。Active 写入，Standby 读取。
- **ZooKeeper (ZK)**：提供分布式锁和状态监控，用于选举 Active NameNode。
- **ZKFailoverController (ZKFC)**：独立的进程，负责与 ZK 通信，监控 NameNode 的健康状态，执行故障切换。

在 HA 架构下，元数据的持久化和恢复从“手动、定期、有损”变成了“自动、实时、无损”，真正实现了企业级的高可用。

# 5、FSImage 和 Edits 的查看与配置

## 5.1 查看 FSImage 文件

FSImage 是二进制格式，需要使用 `hdfs oiv` (Offline Image Viewer) 工具将其转换为可读格式（如 XML 或 CSV）。

```bash
# 将 fsimage_0000000000000001234 转换为 XML 格式
hdfs oiv -i fsimage_0000000000000001234 -o fsimage.xml -p XML

# 查看转换后的内容
cat fsimage.xml
```

## 5.2 查看 Edits 文件

Edits 也是二进制格式，使用 `hdfs oev` (Offline Edits Viewer) 工具查看。

```bash
# 将 edits_0000000000000001235-0000000000000001240 转换为 XML
hdfs oev -i edits_0000000000000001235-0000000000000001240 -o edits.xml

# 查看具体操作记录
cat edits.xml
```

## 5.3 关键配置参数

在 `hdfs-site.xml` 中：

```xml
<!-- NameNode 元数据存储目录，建议配置多个，逗号分隔 -->
<property>
    <name>dfs.namenode.name.dir</name>
    <value>file:///data1/namenode,file:///data2/namenode</value>
</property>

<!-- SecondaryNameNode 存储目录 -->
<property>
    <name>dfs.namenode.checkpoint.dir</name>
    <value>file:///data/namesecondary</value>
</property>

<!-- Checkpoint 时间间隔（秒），默认 3600 -->
<property>
    <name>dfs.namenode.checkpoint.period</name>
    <value>3600</value>
</property>

<!-- Checkpoint 触发的事务数阈值，默认 1000000 -->
<property>
    <name>dfs.namenode.checkpoint.txns</name>
    <value>1000000</value>
</property>
```

---

# 6、总结

HDFS NameNode 的元数据管理机制，是一个典型的 **内存加速 + 磁盘持久化 + 定期合并 + 冗余备份**​ 的设计范式。

1. **正常运行时**，NameNode 通过 **“内存命名空间 + FSImage 全量快照 + Edits 增量日志”**​ 的组合，在保证毫秒级响应速度的同时，通过顺序写日志确保数据不丢失。
2. **长期运行时**，**Checkpoint 机制**（由 SecondaryNameNode 或 Standby NameNode 执行）定期将 Edits 合并到 FSImage，防止日志无限膨胀，确保重启恢复速度。
3. **发生故障时**，根据损坏程度，可以通过 **直接重启**、**利用多目录冗余恢复**​ 或 **从 SecondaryNameNode 导入**​ 等方式找回元数据，极端情况下甚至能通过 DataNode 的块报告重建文件系统。
4. **在 Hadoop 3 HA 架构中**，通过引入 **Active/Standby NameNode、JournalNode、ZooKeeper 和 ZKFC**，将元数据同步和故障恢复做到了自动化和实时化，彻底消除了 NameNode 的单点故障，实现了服务的高可用。

理解这套机制，不仅能帮助我们更好地运维 HDFS 集群，也为理解其他分布式系统（如 Etcd、ZooKeeper 自身）的数据一致性设计提供了很好的参考。
