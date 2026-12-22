# HDFS 运维管理

本文介绍 HDFS 服务重启、状态检查、副本管理、数据均衡和回收站配置。HDFS 命令以 `hadoop` 用户在 Master 或 Client 节点上执行。控制台服务管理入口见[服务管理](/uhadoop/guide/service/index)。

## 重启 HDFS 服务

优先在控制台重启服务。进入集群管理，打开**服务管理**页面，选择 HDFS 服务后点击重启。服务异常或参数修改后需要使配置生效时，可以通过该操作重启。详细说明见[服务管理](/uhadoop/guide/service/index)。

也可以在集群节点上使用服务脚本重启单个角色。常用 HDFS 服务名称如下。

| 角色 | 服务名称 | 部署节点 |
| --- | --- | --- |
| NameNode | `hadoop-hdfs-namenode` | master1、master2 |
| DataNode | `hadoop-hdfs-datanode` | Core 节点 |
| JournalNode | `hadoop-hdfs-journalnode` | master1、master2、Core1 |
| ZKFC | `hadoop-hdfs-zkfc` | master1、master2 |
| HttpFS | `hadoop-hdfs-httpfs` | master1、master2 |

在对应节点以 root 用户执行 `service <服务名称> restart`。例如重启 NameNode 执行 `service hadoop-hdfs-namenode restart`。重启整个 Hadoop 服务时使用控制台的服务管理页面。

## 查看集群状态与 DataNode 信息

执行 `hdfs dfsadmin -report` 查看 HDFS 容量、副本状态和 DataNode 列表。输出中的关键字段如下。

- `Configured Capacity` 和 `Present Capacity` 表示配置容量和当前可用容量。
- `DFS Remaining` 表示 HDFS 剩余可用空间。
- `Under-replicated blocks`、`Corrupt blocks` 和 `Missing blocks` 分别表示副本不足块、损坏块和缺失块的数量。
- `Live datanodes` 列出已注册的 DataNode 及其容量和负载信息。

如果 `Live datanodes` 数量减少，或者 `Under-replicated blocks`、`Corrupt blocks`、`Missing blocks` 数量增加，需要检查对应节点的服务和磁盘状态。

## 查看 NameNode 主备状态

执行 `hdfs haadmin -getAllServiceState` 查看两个 NameNode 的状态。输出示例如下，`******` 为实际集群标识。

```text
uhadoop-******-master1:8020 active
uhadoop-******-master2:8020 standby
```

同一时刻只有一个 NameNode 处于 active 状态，另一个处于 standby 状态。master1 和 master2 的 50070 端口都提供 HDFS Web UI，只有 active 节点处理读写请求。向 standby 节点发送 WebHDFS 请求会返回 HTTP 403 `StandbyException`，处理方式见[HDFS 数据访问接口](/uhadoop/developer/hdfs/api)。客户端使用 `hdfs://Ucluster` 时会自动选择 active NameNode。

## 检查文件系统健康

执行 `hdfs fsck /` 检查根路径下的文件系统健康状态。输出末尾为 `The filesystem under path '/' is HEALTHY` 表示文件系统健康。输出中的数值随集群数据变化，示例输出如下。

```text
Total size:    455660769497 B (Total open files size: 44723814 B)
Total dirs:    47975
Total files:   70456
Total blocks (validated):  69916 (avg. block size 6517260 B)
Minimally replicated blocks:   69916 (100.0 %)
Over-replicated blocks:    0 (0.0 %)
Under-replicated blocks:   87 (0.12443504 %)
Mis-replicated blocks:     0 (0.0 %)
Default replication factor:    3
Average block replication: 3.0011585
Corrupt blocks:        0
Missing replicas:      522 (0.24815665 %)
Number of data-nodes:      4
Number of racks:       1
FSCK ended at Thu Nov 24 16:08:12 CST 2016 in 2044 milliseconds

The filesystem under path '/' is HEALTHY
```

输出末尾不是 `HEALTHY` 时，文件系统可能存在损坏块或缺失块。结合 `Corrupt blocks`、`Missing blocks` 等计数和 `hdfs dfsadmin -report` 的输出排查问题。

## 调整副本数

修改单个文件的副本数使用 `hadoop fs -setrep -w 2 <path>`，命令用法见[HDFS 命令参考](/uhadoop/developer/hdfs/commands)。递归调整目录下所有文件时使用 `hdfs dfs -setrep -R -w 2 /data`，其中 `-R` 表示递归处理子目录，`-w` 表示等待副本复制完成后再返回。示例路径请替换为实际目录。

集群默认副本数为 3。降低副本数会减少数据占用的空间，也会降低数据冗余。

## 均衡数据

新增或扩容 Core 节点后，可以执行数据均衡。控制台提供**数据均衡**功能，操作说明见[数据均衡](/uhadoop/guide/instance/balance)。

也可以在 Master 节点使用命令启动均衡。例如 `/home/hadoop/sbin/start-balancer.sh -threshold 10` 或 `hdfs balancer -threshold 10` 以阈值 10 启动数据均衡。阈值的含义是 DataNode 磁盘使用率与集群平均使用率的差值，当差值小于阈值时均衡退出。

数据均衡会占用网络和磁盘资源，可能影响 HDFS 读写和 YARN 任务执行，建议在业务低峰期执行。均衡带宽由 `hdfs-site.xml` 中的 `dfs.balance.bandwidthPerSec` 控制，单位为字节每秒。例如：

```xml
<property>
    <name>dfs.balance.bandwidthPerSec</name>
    <value>10485760</value>
</property>
```

`10485760` 字节每秒约等于 10 MiB/s。带宽数值设置过大可能影响正常的 HDFS 读写和 YARN 任务执行。通过控制台**服务管理** > **参数配置**修改 `hdfs-site.xml` 中的参数，修改后需要重启 Hadoop 服务才能生效。相关 FAQ 见 [Hadoop FAQ](/uhadoop/user/hadoop)。

## 配置回收站

HDFS 默认开启回收站，`fs.trash.interval=7320`，单位为分钟，约 5 天。`fs.trash.checkpoint.interval` 是检查周期，默认值等于 `fs.trash.interval`。

删除文件时，不带 `-skipTrash` 的 `hadoop fs -rm` 会将文件移入 `.Trash` 目录。文件按 `yyMMddHHmm` 形式生成检查点，检查周期和保留时间都为 7320 分钟时，文件通常会在 5 到 10 天后被清理。带 `-skipTrash` 的删除操作直接释放空间，不经过回收站。

需要调整保留时间或检查周期时，在控制台**服务管理** > **参数配置**中修改 `hdfs-site.xml` 的 `fs.trash.interval` 和 `fs.trash.checkpoint.interval`，修改后重启 Hadoop 服务生效。回收站占用空间和清理的更多说明见 [Hadoop FAQ](/uhadoop/user/hadoop)，删除命令见[HDFS 命令参考](/uhadoop/developer/hdfs/commands)。

## 相关页面

以下页面提供相关操作说明。

- 命令行文件操作见[HDFS 命令参考](/uhadoop/developer/hdfs/commands)。
- WebHDFS、HttpFS 和客户端程序访问见[HDFS 数据访问接口](/uhadoop/developer/hdfs/api)。
- 服务架构与端口见[HDFS 服务概览](/uhadoop/developer/hdfs/overview)。
- 常见问题见 [Hadoop FAQ](/uhadoop/user/hadoop)。
