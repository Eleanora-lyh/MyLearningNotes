# 1、前情提要

这篇文章 [【Hadoop01】HDFS 读写过程：从副本放置到 Pipeline 与数据校验](https://eleanora-lyh.github.io/MyLearningNotes/posts/hadoop/hdfs%E8%AF%BB%E5%86%99%E8%BF%87%E7%A8%8B/) 中，我们从宏观的视角描述了Client是如何通过NameNode和DataNode之间交互把数据成功写入的（没有深入探究写入数据之后NameNode、DataNode之间是如何维护数据的）

HDFS 集群主要由**一个负责管理元数据的 NameNode** 和**多个负责保存实际数据的 DataNode** 构成：

| 守护进程       | 保存内容                                                                 | 例如，HDFS 中有文件`/data/orders.csv`                                                                                             |
| ---------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| 多个DataNode | 实际数据：文件切分后的 Block<br/>DataNode02：blk_101<br/>DataNode03：blk_102<br/> | DataNode01：blk_101、blk_102                                                                                                 |
| 一个NameNode | 元数据：文件名、目录结构、权限、文件由哪些 Block 组成等                                      | /data/orders.csv<br/>├── owner = user1<br/>├── permission = rw-r--<br/>├── replication<br/>└── blocks = [blk_101, blk_ = 3 |

**问题是：如果 NameNode 只把元数据放在内存中，一旦进程重启，文件和目录信息不就全部丢失了吗？**

答：**NameNode 会把 HDFS 元数据同时维护在内存和磁盘中，并在重启或故障后恢复这些元数据**

为达成持久化存储的目的，NameNode 需要两类磁盘文件：

```plain
FSImage = 某个时间点的完整元数据快照
Edits   = FSImage 生成之后发生的元数据修改日志
```

后面会详细展开这两个文件如何产生、如何更新、如何合并，以及如何用于恢复 NameNode。

> ps：如果不知道什么是守护进程？守护进程如何启动？详见下面的2、Daemon（守护进程）

# 2、Daemon（守护进程）

Daemon（守护进程）​ 就是在**后台持续运行、不直接跟用户交互**、专门负责一类职责的程序。

在 HDFS 里，NameNode、DataNode、SecondaryNameNode、ResourceManager、NodeManager、JobHistoryServer 都是 daemon 守护进程角色：

- **NameNode daemon**：专职**元数据管理**（目录树、文件→块映射）
- **DataNode daemon**：专职**数据块存储**
- **SecondaryNameNode daemon**：专职**检查点合并**

> 它们启动后就在那一直跑着，等着别人来请求，自己不会退出。

## 1.1 单进程启停（xx --daemon start Target）

daemon就是守护进程的英文，当想**精确单独管理**某个守护进程时，相关的命令都带有`daemon`。把 `start` 换成 `stop` 就是停止。这套是**在哪台机器执行，就启停哪台机器上的那个进程**，不走 SSH 远程分发。

| 组件                | Hadoop 2.x 写法                                 | Hadoop 3.x 写法（推荐）                       |
| ----------------- | --------------------------------------------- | --------------------------------------- |
| NameNode          | `hadoop-daemon.sh start namenode`             | `hdfs --daemon start namenode`          |
| DataNode          | `hadoop-daemon.sh start datanode`             | `hdfs --daemon start datanode`          |
| SecondaryNameNode | `hadoop-daemon.sh start secondarynamenode`    | `hdfs --daemon start secondarynamenode` |
| ResourceManager   | `yarn-daemon.sh start resourcemanager`        | `yarn --daemon start resourcemanager`   |
| NodeManager       | `yarn-daemon.sh start nodemanager`            | `yarn --daemon start nodemanager`       |
| JobHistoryServer  | `mr-jobhistory-daemon.sh start historyserver` | `yarn --daemon start historyserver`     |

守护进程启动完毕之后，系统里会多一个对应的常驻 Java 进程，可以使用`jps命令`查看

```bash
[hadoop@node1 ~]$ jps
4608 NameNode
5063 SecondaryNameNode
5421 NodeManager
5789 Jps
5294 ResourceManager
```

## 1.2 分层启停（start-xx.sh）的使用

分层启停本质上就是将启动的命令划分为hdf层（namenode、datanode、secondarynamenode）、yarn层（ResourceManagerNodeManager），然后通过事先写好的脚本封装相关进程的启动命令。

这样hdf层只需要一个命令（本质就是个脚本），而不需要`hdfs --daemon start xx`这样分三次启动namenode、datanode、secondarynamenode了。

使用时，步骤如下：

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

## 1.3 分层启停（start-xx.sh）原理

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

# 3、传统Secondary NameNode checkpoint 机制

这部分将的是**Hadoop 2.6/CDH 5.14** 左右、非 NameNode HA 架构下的**传统 Secondary NameNode checkpoint 机制**是如何进行HFDS数据持久化，并保证数据一致性的。

## 3.1 首次搭建集群并格式化NameNode启动

这是所有流程的起点，当管理员第一次执行`hdfs namenode -format`，其底层执行的是 `NameNode` 类的 `format` 方法，核心动作只有一件：在 dfs.namenode.name.dir 配置的目录里，初始化一套“空白但合法”的元数据。

1、创建目录结构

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

2、`VERSION` 文件

```plain
# Thu Jan 01 00:00:00 CST 2026
namespaceID=123456789（命名空间唯一标识，NameNode 每次格式化都会生成新的）
clusterID=CID-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx（集群唯一标识，DataNode 靠它判断“我属于哪个集群”）
blockpoolID=BP-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx（块池 ID，HA 和多命名空间时用于区分不同 NN 的块）
storageType=NAME_NODE
layoutVersion=-65（元数据文件格式的版本号，升级时才会变）
```

3、`fsimage_0000000000000000000` 文件

- 一个**空的命名空间**：只有根目录 `/`，没有任何用户文件
- 事务 ID 为 `0`，表示“从零开始”
- 附带 `.md5` 校验文件，防止镜像损坏

4、`seen_txid` 文件

- 记录**下一个待写入的 edits 事务 ID**
- 格式化后内容是 `0`，表示“还没有任何编辑日志”

5、`in_use.lock` 文件

- 防止**同一目录被多个 NameNode 进程同时加载**
- 启动时创建，正常退出时删除；如果异常退出，重启时会检查并提示

这不是在格式化 DataNode 上的磁盘，也不是创建用户文件。它主要是在告诉 NameNode：从现在开始，你负责管理一个新的 HDFS 命名空间。



### 为什么已经投入使用的集群不能随意重新格式化 NameNode？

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

## 3.2 NameNode 正常启动时的元数据恢复流程

在 HDFS（以及类似的分布式文件系统）中，**NameNode 的元数据**实际上由**两大部分：命名空间+块映射** 构成：

| 组成部分                   | 说明                                                       | 是否持久化到磁盘（FSImage/Edits）                                   |
| ---------------------- | -------------------------------------------------------- | --------------------------------------------------------- |
| **命名空间（Namespace）**    | 文件系统目录树结构、文件/目录的属性（权限、修改时间、副本数等）、文件与数据块的映射关系（即每个文件包含哪些块） | ✅ 是，因为这部分数据是固定的，所以可以通过 FSImage + Edits 完整记录并持久化到硬盘        |
| **块映射（Block Mapping）** | 每个数据块（Block）实际存储在哪些 DataNode 上（即块的位置信息）                  | ❌ 否，因为副本位置会不停变化，无法保存这种实时位置，所以这部分**不持久化**到 FSImage 或 Edits |

NameNode 启动后，要经历以下阶段才能拥有**完整可用的元数据**：

1. **恢复命名空间状态**：加载 FSImage 并重放 Edits​ → 得到最新命名空间状态（文件树 + 文件到块的映射）。
2. **进入安全模式（Safemode）**：此时 NameNode 已拥有命名空间，但还不知道块的具体位置。
3. **恢复块映射****：各个 DataNode 向 NameNode 汇报自己持有的块列表（块报告Block Report）。NameNode 根据块报告，将每个块与实际的 DataNode 地址关联起来，形成完整的**块映射表**。
4. **退出安全模式**：此时 NameNode 才拥有**完整的元数据**（命名空间 + 块映射），可以对外提供正常的读写服务。

所以，**最新命名空间状态只是 NameNode 元数据的一部分**，缺少了块位置信息，NameNode 仍然无法响应客户端的读请求（因为不知道去哪里读数据）。更详细的阶段步骤解读如下。

---

### 命名空间状态的恢复

命名空间状态指的是文件系统目录结构、文件属性以及**文件由哪些块组成**的映射关系。已知：**最新命名空间状态 = 最新 FSImage + 该 FSImage 之后产生的所有 Edits**

NameNode 启动时把本地磁盘的持久化数据通过**加载最新快照（fsimage）+ 重放增量日志（edits）** 的方式，重建出完整的、最新的**命名空间**并保存于**内存中**。

- FSImage：HDFS 元数据的**完整快照**（全量备份），包含了文件系统目录树、文件属性、块位置映射等所有信息在某个时间点（TxID 1000）的状态。

- Edits：因为 FSImage 不会实时更新（生成开销大），所以在它之后又会产生新的元数据操作，这些操作被记录在 **Edits 日志**​ 中

，命名空间的恢复流程包含如下步骤：

**1、找到最新的 FSImage**

引入一个新概念 TxID（事务 ID） ：每个元数据修改操作（如创建、删除文件）都会被分配一个全局递增的事务 ID。例如，`fsimage_1000` 表示这个快照已经包含了所有 TxID ≤ 1000 的修改。

定位 `fsimage_1000`，它代表截至 TxID 1000 的全量元数据（当前的fsimage已经包含截至 TxID 1000 的元数据修改）

**2、把 FSImage 加载到内存**

NameNode 将NameNode 将磁盘上的 FSImage 文件读入内存，解析成内存中的数据结构。

加载完成后，内存中会重建出和快照时刻完全一致的文件系统树，举例如下

```plain text
/
├── data
│   ├── users.csv
│   └── orders.csv
└── logs
```

这代表在 TxID 1000 时，HDFS 的根目录下有 `data` 和 `logs` 两个子目录，`data` 下有 `users.csv` 和 `orders.csv`（**此时内存状态是“过去”的**——它只反映到 TxID 1000，之后的修改还没体现）

**3、重放 FSImage 之后的 Edits**

磁盘上可能存在 `edits_1001-1200` 这样的文件，它记录了从 TxID 1001 到 1200 的所有元数据操作（共 200 个）。

NameNode 会严格按照事务 ID 的顺序，将日志中的操作**重新执行一遍**，应用到内存中的目录树上。

```plain text
TxID 1001：创建 /data/products.csv → 内存中 data 目录下新增该文件。
TxID 1002：删除 /logs/old.log → 内存中 logs 目录下的 old.log 被移除。
TxID 1003：修改 /data/users.csv 权限 → 更新该文件的权限属性。
...
TxID 1200：重命名某个文件
```

重放结束后，内存中的目录树就**精确恢复到 TxID 1200 时的状态**，也就是最新的命名空间状态。此时 NameNode 拥有了完整的、最新的命名空间状态。

**4、创建新的日志段**

当 Edits 重放完成后，进入安全模式之前（或同时）的这个重放期间产生的任何新操作（如果有的话）不会被记录到旧的 edits 文件中，而是直接写入新的 edits_inprogress，保证日志连续性。

具体来说，此时NameNode 会创建一个新的日志文件，命名为 `edits_inprogress_0000000000000001201`（或简写为 `edits_inprogress_1201`）。这个文件用于记录 TxID 1201 及以后的所有新的元数据操作。同时，旧的 Edits 日志（如 `edits_1001-1200`）可以被归档或合并，以便下次启动时使用。

整体流程可以总结如下：

```plain text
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
创建 edits_inprogress_1201  → 记录重放期间的操作
```

### 进入安全模式，标志命名空间已恢复

命名空间恢复完成后会进入安全模式（Safemode），这个保护状态是命名空间已就绪，但块映射尚未开始或未完成的临界点。此时 NameNode 已拥有命名空间，但还不知道块的具体位置。

### 块映射的恢复

FSImage 可以告诉 NameNode：`/data/orders.csv 使用了 blk_101、blk_102`，但由于可能发生如下事件Block的副本位置就会不停变化：

- DataNode 可能宕机；

- 磁盘可能损坏；

- Balancer 可能移动 Block；

- NameNode 可能创建新副本；

- 某些副本可能被删除。

**所以块位置信息是动态构建的，无法持久化到磁盘**，需要FSImage/Edits之外的另一套恢复流程。

1、DataNode 启动，向 NameNode 注册

2、DataNode 向 NameNode 发送完整 Block Report（自己持有的块列表）

3、**重建块映射**：NameNode 根据块报告，在内存中将每个块与实际的 DataNode 地址关联起来，形成完整的**块映射表**。

4、DataNode 后续通过心跳和增量 Block Report 持续报告状态

### 退出安全模式，标志所有恢复进度完成

当NameNode收到了DataNode所有的块报告后，或DataNode满足最小副本条件（默认情况下，当 99.9% 的块至少达到其最小副本数），此时NameNode 拥有**完整的元数据**（命名空间 + 块映射）就会退出安全模式，并对外提供正常的读写服务。



**NameNode daemon**：专职**元数据管理**（目录树、文件→块映射）

- **DataNode daemon**：专职**数据块存储**
- **SecondaryNameNode daemon**：专职**检查点合并

| 组件            | 核心职责                                                                                                                                                   | 是否存储真实数据         |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------- |
| **NameNode**​ | **元数据管理**：<br>1. 维护文件系统的目录树（文件名、权限、修改时间等）<br>2. 记录每个文件被切分成了哪几个 Block，以及这些 Block 存储在哪些 DataNode 上<br>3. 处理客户端的读写请求（告诉客户端去哪读/写）<br>4. 管理 DataNode 的心跳和状态 | **不存储**<br>只存元数据 |
| **DataNode**​ | **数据块存储**：<br>1. 实际存储文件的数据块（Block）<br>2. 负责数据块的读写、校验<br>3. 定期向 NameNode 发送心跳和块报告（汇报自己有哪些块）                                                             | **存储**<br>存真实数据  |

| 原笔记说法                               | 更准确的理解                                                               |
| ----------------------------------- | -------------------------------------------------------------------- |
| 每次操作不写 FSImage，是因为会反复加载 FSImage 到内存 | NameNode 命名空间本来就在内存中；不直接修改 FSImage，是因为反复重写完整镜像代价太高                   |
| FSImage 保存所有 Block 位于哪些 DataNode    | FSImage 保存文件与 Block ID 的关系；Block 的 DataNode 位置主要通过 Block Report 动态重建 |
| Secondary NameNode 是 NameNode 的备份   | Secondary NameNode 是 checkpoint 节点，不是热备或强一致性备份                       |
| checkpoint 时 NameNode 停止记录 edits    | NameNode 滚动 edit log，并立即在新的 `edits_inprogress_*` 中继续记录               |
| Hadoop 2.6 使用 `edits.new`           | Hadoop 2.x 通常使用带事务 ID 的 `edits_inprogress_<txid>`                    |
| checkpoint 后文件固定改名为 `fsimage`       | Hadoop 2.x 通常生成带 transaction ID 的 `fsimage_<txid>`                   |
| 时间到 1 小时就立即合并                       | Secondary NameNode 周期检查时间和事务数量条件，达到条件后发起 checkpoint                  |
| 多个元数据目录就是 RAID 1                    | NameNode 多目录复制和 RAID 1 位于不同层次                                        |
| 把 Secondary NameNode 的目录全部复制过去即可恢复  | 需要校验 cluster ID、namespace ID、transaction ID、VERSION、MD5 和 edits 连续性  |
| 可以直接 `rm -rf` NameNode 元数据          | 仅适用于可重建的实验环境；生产环境必须先完整备份并采用正式恢复方案                                    |

简单比喻：**NameNode 是“图书管理员”（知道书在哪、谁借了），DataNode 是“书架”（真正放书的地方）。**

# 9.1 NameNode 与 DataNode 启动

## NameNode 工作机制

1. 第一次启动 NameNode 格式化后，创建 fsimage 和 edits 文件。如果不是第一次启动，直接加载编辑日志和镜像文件到内存。

2. 客户端对元数据进行增删改的请求。

3. NameNode 记录操作日志，更新滚动日志。

4. NameNode 在内存中对数据进行增删改查。

## Secondary NameNode

1. Secondary NameNode 询问 NameNode 是否需要 checkpoint，直接带回 NameNode 是否检查结果。

2. Secondary NameNode 请求执行 checkpoint。

3. NameNode 滚动正在写的 edits 日志。

4. 将滚动前的编辑日志和镜像文件拷贝到 Secondary NameNode。

5. Secondary NameNode 加载编辑日志和镜像文件到内存，并合并。

6. 生成新的镜像文件 `fsimage.chkpoint`。

7. 拷贝 `fsimage.chkpoint` 到 NameNode。

8. NameNode 将 `fsimage.chkpoint` 重新命名成 `fsimage`。

---

# 9.2 FSImage 与 Edits 详解

所有的元数据信息都保存在了 FSImage 与 Edits 文件当中，这两个文件就记录了所有数据的元数据信息，元数据信息的保存目录配置在了 `hdfs-site.xml` 当中。

```xml
<!-- fsimage 文件存储的路径 -->

<property>

    <name>dfs.namenode.name.dir</name>

    <value>file:///opt/hadoop-2.6.0-cdh5.14.0/hadoopDatas/...</value>

</property>

<!-- edits 文件存储的路径 -->

<property>

    <name>dfs.namenode.edits.dir</name>

    <value>file:///opt/hadoop-2.6.0-cdh5.14.0/hadoopDatas/...</value>

</property>
```

客户端对 HDFS 进行写文件时，会首先被记录在 edits 文件中。

edits 修改时，元数据也会更新。

每次 HDFS 更新时，edits 先更新后，客户端才会看到最新信息。

FSImage：是 NameNode 中关于元数据的镜像，一般称为检查点。

一般开始时，对 NameNode 的操作都放在 edits 中，为什么不放在 FSImage 中呢？

因为 FSImage 是 NameNode 的完整镜像，内容很大。如果每次都加载到内存的话，生成树状拓扑结构，这是非常耗内存和 CPU 的。

FSImage 内容包含了 NameNode 管理下的所有 DataNode 中文件及文件 Block，以及 Block 所在 DataNode 的元数据信息。随着 edits 内容增大，就需要在一定时间点和 FSImage 合并。

---

# 9.3 FSImage 文件当中的文件信息查看

使用命令 `hdfs oiv`：

```bash
cd /opt/hadoop-2.6.0-cdh5.14.0/hadoopDatas/namenodeDatas/current

hdfs oiv \

  -i fsimage_0000000000000000112 \

  -p XML \

  -o hello.xml
```

---

# 9.4 Edits 当中的文件信息查看

查看命令 `hdfs oev`：

```bash
cd /opt/hadoop-2.6.0-cdh5.14.0/hadoopDatas/dfs/nn/edits

hdfs oev \

  -i edits_0000000000000000112-0000000000000000113 \

  -o myedits.xml
```

---

# 9.5 Secondary NameNode 如何辅助管理 FSImage 与 Edits 文件

1. Secondary NameNode 通知 NameNode 切换 editlog。

2. Secondary NameNode 从 NameNode 中获得 FSImage 和 editlog，通过 HTTP 方式。

3. Secondary NameNode 将 FSImage 载入内存，然后开始合并 editlog，合并之后成为新的 FSImage。

4. Secondary NameNode 将新的 FSImage 发回给 NameNode。

5. NameNode 用新的 FSImage 替换旧的 FSImage。

完成合并的是 Secondary NameNode。Secondary NameNode 会请求 NameNode 停止使用 edits，暂时将新写操作放入一个新的文件中，即 `edits.new`。

Secondary NameNode 从 NameNode 中通过 HTTP GET 获得 edits。因为要和 FSImage 合并，所以也是通过 HTTP GET 的方式把 FSImage 加载到内存，然后逐一执行具体对文件系统的操作，与 FSImage 合并，生成新的 FSImage。然后把 FSImage 发送给 NameNode，通过 HTTP POST 的方式。

NameNode 从 Secondary NameNode 获得了 FSImage 后，会把原有的 FSImage 替换为新的 FSImage，把 `edits.new` 变成 edits，同时会更新 FSImage。

Hadoop 进入安全模式时，需要管理员使用 `dfsadmin` 的 `save namespace` 来创建新的检查点。

Secondary NameNode 在合并 edits 和 FSImage 时需要消耗内存，和 NameNode 差不多，所以一般把 NameNode 和 Secondary NameNode 放在不同的机器上。

FSImage 与 edits 的合并时机取决于两个参数。

第一个参数：时间达到一个小时，FSImage 与 edits 就会进行合并。

```properties
dfs.namenode.checkpoint.period=3600
```

第二个参数：HDFS 操作达到 1000000 次也会进行合并。

```properties
dfs.namenode.checkpoint.txns=1000000
```

第三个参数：每隔多长时间检查一次 HDFS 的操作次数。

```properties
dfs.namenode.checkpoint.check.period=60
```

---

# 9.6 NameNode 元数据信息多目录配置

为了保证元数据的安全性，我们一般都是先确定好磁盘挂载目录，将元数据的磁盘做 RAID 1。

NameNode 的本地目录可以配置成多个，且每个目录存放内容相同，增加了可靠性。

具体配置方案：

## hdfs-site.xml

```xml
<property>

    <name>dfs.namenode.name.dir</name>

    <value>file:///export/servers/hadoop-2.6.0-cdh5.14.0/hadoopDatas/...</value>

</property>
```

---

# 9.7 NameNode 故障恢复

在 Secondary NameNode 对 NameNode 当中的 FSImage 和 edits 进行合并时，每次都会先将 NameNode 的 FSImage 与 edits 文件拷贝一份过来。

所以 FSImage 与 edits 文件在 Secondary NameNode 当中也会保存一份。如果 NameNode 的 FSImage 与 edits 文件损坏，那么我们可以将 Secondary NameNode 当中的 FSImage 与 edits 拷贝过去给 NameNode 继续使用，只不过有可能会丢失一部分数据。

这里涉及几个配置选项。

## NameNode 保存 FSImage 的配置路径

```xml
<!-- NameNode 元数据存储路径，图片右侧内容被截断 -->

<property>

    <name>dfs.namenode.name.dir</name>

    <value>file:///export/servers/hadoop-2.6.0-cdh5.14.0/hadoopDatas/...</value>

</property>
```

## NameNode 保存 edits 文件的配置路径

```xml
<property>

    <name>dfs.namenode.edits.dir</name>

    <value>file:///export/servers/hadoop-2.6.0-cdh5.14.0/hadoopDatas/...</value>

</property>
```

## Secondary NameNode 保存 FSImage 文件的配置路径

```xml
<property>

    <name>dfs.namenode.checkpoint.dir</name>

    <value>file:///export/servers/hadoop-2.6.0-cdh5.14.0/hadoopDatas/...</value>

</property>
```

## Secondary NameNode 保存 edits 文件的配置路径

```xml
<property>

    <name>dfs.namenode.checkpoint.edits.dir</name>

    <value>file:///export/servers/hadoop-2.6.0-cdh5.14.0/hadoopDatas/...</value>

</property>
```

## 模拟 NameNode 故障恢复

1. 杀死 NameNode 进程：使用 `jps` 查看 NameNode 的进程号，使用 `kill -9` 直接杀死。

2. 删除 NameNode 的 FSImage 文件和 edits 文件。

根据上述配置，找到 NameNode 放置 FSImage 和 edits 的路径，使用下面的命令删除：

```bash
rm -rf <NameNode 元数据目录中的内容>
```

3. 将 Secondary NameNode 的 FSImage 与 edits 文件复制到 NameNode 的 FSImage 与 edits 文件目录。

根据上述配置，找到 Secondary NameNode 的 FSImage 和 edits 路径，将内容使用 `cp -r` 全部复制到 NameNode 对应的目录下。

4. 重新启动 NameNode，观察数据是否存在。
