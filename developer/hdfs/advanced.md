# HDFS 高阶使用

本文介绍 HDFS 服务重启、数据均衡、DFSAdmin 常用命令、快照、配额、节点下线、NameNode 主备状态、文件系统健康和副本管理。HDFS 命令以 `hadoop` 用户在 Master 或 Client 节点执行。控制台服务管理入口见[服务管理](/uhadoop/guide/service/index)。

## 重启 HDFS 服务

优先在控制台重启服务。进入集群管理，打开**服务管理**页面，选择 HDFS 服务后点击重启。服务异常或参数修改后需要使配置生效时，可以通过该操作重启，见[服务管理](/uhadoop/guide/service/index)。

也可以在集群节点上使用服务脚本重启单个角色。常用 HDFS 服务名称如下。

| 角色 | 服务名称 | 部署节点 |
| --- | --- | --- |
| NameNode | `hadoop-hdfs-namenode` | master1、master2 |
| DataNode | `hadoop-hdfs-datanode` | Core 节点 |
| JournalNode | `hadoop-hdfs-journalnode` | master1、master2、Core1 |
| ZKFC | `hadoop-hdfs-zkfc` | master1、master2 |
| HttpFS | `hadoop-hdfs-httpfs` | master1、master2 |

在对应节点以 root 用户执行 `service <服务名称> restart`。例如重启 NameNode 执行 `service hadoop-hdfs-namenode restart`。重启整个 Hadoop 服务时使用控制台的服务管理页面。

## 数据均衡（Balance）

新增或扩容 Core 节点、DataNode 磁盘使用率不均衡时，可以执行数据均衡。Balancer 会从磁盘使用率高的 DataNode 向磁盘使用率低的 DataNode 迁移数据块，直到满足阈值条件。

### 通过控制台执行

集群管理页面的**数据均衡**功能可以执行均衡，操作说明见[数据均衡](/uhadoop/guide/instance/balance)。控制台提供磁盘使用率和占用带宽两个参数。数据均衡会占用网络和磁盘资源，建议在业务低峰期执行。

### 低使用率集群手动均衡

如果集群 HDFS 总容量较大而实际使用率较低，控制台“数据均衡”的磁盘使用率阈值最小为 5，可能无法触发数据均衡。例如总容量 1000TB、实际数据 40TB 时使用率约为 4%，新增 Core 节点后新节点上可能没有数据。

此时在 Master 节点执行手动均衡脚本，将带宽设置为 300 MiB/s，磁盘使用率差值设置为 1%。

```bash
bash /home/hadoop/.versions/umrAgent/script/balance.sh 314572800 1
```

第一个参数为均衡带宽，单位为字节每秒，`314572800` 约等于 300 MiB/s；第二个参数为磁盘使用率差值阈值，单位为百分比。脚本会调用 `hdfs dfsadmin -setBalancerBandwidth` 设置带宽，并通过 `start-balancer.sh` 启动均衡。

如果需要中止均衡，执行以下命令。

```bash
bash /home/hadoop/sbin/stop-balancer.sh
```

### 通过命令行执行

执行以下命令查看 Balancer 参数帮助。

```bash
hdfs balancer -help
```

常用参数如下。

| 参数 | 说明 |
| --- | --- |
| `-threshold <百分比>` | DataNode 磁盘使用率与集群平均使用率的差值阈值，小于阈值时停止均衡，默认 10 |
| `-policy` | 均衡策略，可选 `datanode` 或 `blockpool` |
| `-include`、`-exclude` | 只包含或排除指定 DataNode |
| `-idleiterations <次数>` | 连续没有数据块可移动的迭代次数达到该值后退出 |
| `-blockpools <列表>` | 只均衡指定 blockpool |

使用 `/home/hadoop/sbin/start-balancer.sh` 或 `hdfs balancer` 启动均衡。例如以阈值 5 执行：

```bash
/home/hadoop/sbin/start-balancer.sh -threshold 5
```

或

```bash
hdfs balancer -threshold 5
```

集群达到均衡条件时会输出 `The cluster is balanced. Exiting...`。执行时可使用 `-idleiterations` 控制连续空闲迭代的退出条件。

数据均衡一般包括获取 DataNode 磁盘使用情况、计算待迁移数据块、迁移数据块并更新元数据、循环执行直到满足阈值等步骤。出现集群已平衡、没有可移动的数据块、连续多次迭代未移动数据块、与 NameNode 通信异常或已有其他 Balancer 运行时，Balance 工具会退出。

### 均衡参数调优

均衡带宽和并发度由 `hdfs-site.xml` 中的参数控制。常见配置如下，实际值以集群 `hdfs-site.xml` 为准。

| 参数 | 常见配置值 | 说明 |
| --- | --- | --- |
| `dfs.balance.bandwidthPerSec` | `100m` | 均衡带宽，约 100 MiB/s |
| `dfs.datanode.balance.bandwidthPerSec` | `100m` | DataNode 参与均衡的带宽，约 100 MiB/s |
| `dfs.datanode.max.transfer.threads` | `8192` | DataNode 间传输数据块的最大线程数 |
| `dfs.datanode.balance.max.concurrent.moves` | `100` | DataNode 上同时执行均衡移动的最大线程数 |

通过控制台**服务管理** > **参数配置**修改 `hdfs-site.xml` 参数，修改后重启 Hadoop 服务生效。带宽和并发数设置过大时可能影响正常的 HDFS 读写和 YARN 任务执行。

## DFSAdmin 命令

`hdfs dfsadmin` 提供 HDFS 管理命令，部分命令需要超级用户权限。执行 `hdfs dfsadmin -help` 查看全部命令和用法。

### 查看集群状态与 DataNode 信息

执行 `hdfs dfsadmin -report` 查看 HDFS 容量、副本状态和 DataNode 列表。可加 `-live` 或 `-dead` 只查看存活或异常节点。输出中的关键字段如下。

- `Configured Capacity` 和 `Present Capacity` 表示配置容量和当前可用容量。
- `DFS Remaining` 表示 HDFS 剩余可用空间。
- `Under-replicated blocks`、`Corrupt blocks` 和 `Missing blocks` 分别表示副本不足块、损坏块和缺失块的数量。
- `Live datanodes` 列出已注册的 DataNode 及其容量和负载信息。

如果 `Live datanodes` 数量减少，或者 `Under-replicated blocks`、`Corrupt blocks`、`Missing blocks` 数量增加，检查对应节点的服务和磁盘状态。

### 查看安全模式状态

执行 `hdfs dfsadmin -safemode get` 查看 NameNode 安全模式状态。正常状态下各 NameNode 返回 `Safe mode is OFF`。维护时可以使用 `enter`、`leave`、`wait` 或 `forceExit` 子命令。进入安全模式会限制 HDFS 写入，操作前确认业务影响。

### 查看机架拓扑

执行 `hdfs dfsadmin -printTopology` 查看 DataNode 所在机架和节点列表，可用于确认集群机架拓扑和 DataNode 注册情况。

### 刷新节点

修改 NameNode 的 include 或 exclude 节点配置后，执行 `hdfs dfsadmin -refreshNodes` 使配置生效。节点下线通常通过控制台节点操作完成，执行前确认影响范围。

## Snapshot 快照

HDFS 快照是文件系统的只读时间点副本，可用于数据备份和误操作恢复。创建快照时不会复制数据块，只记录块列表和文件大小，因此创建速度较快。

使用快照前需要先为目录开启快照功能。以下示例在 `/tmp/demo` 目录上操作。

```bash
hdfs dfsadmin -allowSnapshot /tmp/demo
hdfs dfs -createSnapshot /tmp/demo snap1
hdfs dfs -createSnapshot /tmp/demo snap2
hdfs snapshotDiff /tmp/demo snap1 snap2
hdfs dfs -renameSnapshot /tmp/demo snap2 snap3
hdfs lsSnapshottableDir
hdfs dfs -deleteSnapshot /tmp/demo snap1
hdfs dfsadmin -disallowSnapshot /tmp/demo
```

## Quotas 配额

HDFS 支持为目录设置名称配额和空间配额。名称配额限制目录下的文件和目录数量，空间配额限制目录数据占用的空间，副本数计入空间配额。

```bash
hdfs dfsadmin -setQuota 100 /tmp/demo
hdfs dfsadmin -setSpaceQuota 100g /tmp/demo
hdfs dfs -count -q -h /tmp/demo
hdfs dfsadmin -clrQuota /tmp/demo
hdfs dfsadmin -clrSpaceQuota /tmp/demo
```

## 下线 DataNode

Core 节点下线通过控制台节点管理页面操作。Core 节点数量必须大于 3 才能删除，Core1 节点不允许删除。操作入口和截图见[节点操作](/uhadoop/guide/node/operation)中的“删除 Core 节点”。

1. 进入集群管理 > 节点管理，在需要下线的 Core 节点操作列中选择下线节点。
2. 节点进入下线中状态后，HDFS 会将该节点上的数据同步到其他 DataNode。
3. 节点状态变为不可用后，点击删除完成节点回收。

下线过程中可使用 `hdfs dfsadmin -report` 查看节点状态和副本情况，确认数据同步完成后再删除节点。

![Core 节点下线入口](/images/guide/datanode_offline.png)

![Core 节点删除](/images/guide/datanode_delete.png)

## 查看 NameNode 主备状态

执行 `hdfs haadmin -getAllServiceState` 查看两个 NameNode 的状态。输出示例如下，`******` 为实际集群标识。

```text
uhadoop-******-master1:8020 active
uhadoop-******-master2:8020 standby
```

同一时刻只有一个 NameNode 处于 active 状态，另一个处于 standby 状态。master1 和 master2 的 50070 端口都提供 HDFS Web UI，只有 active 节点处理读写请求。向 standby 节点发送 WebHDFS 请求会返回 HTTP 403 `StandbyException`，处理方式见[HDFS 开发指南](/uhadoop/developer/hdfs/develop)。客户端使用 `hdfs://Ucluster` 时会自动选择 active NameNode。

## 检查文件系统健康

执行 `hdfs fsck /` 检查根路径下的文件系统健康状态。输出末尾为 `The filesystem under path '/' is HEALTHY` 表示文件系统健康。输出中的数值随集群数据变化，主要关注 `Corrupt blocks`、`Missing blocks` 和副本计数。

输出末尾不是 `HEALTHY` 时，文件系统可能存在损坏块或缺失块。结合 `Corrupt blocks`、`Missing blocks` 和 `hdfs dfsadmin -report` 的输出排查问题。

## 调整副本数

修改单个文件的副本数使用 `hadoop fs -setrep -w 2 <path>`，命令用法见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)。递归调整目录下所有文件时使用 `hdfs dfs -setrep -R -w 2 /data`，其中 `-R` 表示递归处理子目录，`-w` 表示等待副本复制完成后再返回。示例路径请替换为实际目录。

集群默认副本数为 3。降低副本数会减少数据占用的空间，也会降低数据冗余。

## 相关页面

- [HDFS概述](/uhadoop/developer/hdfs/overview)介绍架构和基本概念。
- [HDFS 基础使用](/uhadoop/developer/hdfs/basic)介绍常用文件命令和 Web UI 入口。
- [HDFS 开发指南](/uhadoop/developer/hdfs/develop)介绍 WebHDFS、HttpFS 和 Java 客户端访问。
- [HDFS 最佳实践](/uhadoop/developer/hdfs/best-practices)介绍回收站和读写注意事项。
- [HDFS 常见问题](/uhadoop/developer/hdfs/faq)汇总常见问题。
- [服务管理](/uhadoop/guide/service/index)提供控制台服务重启和参数配置入口。
