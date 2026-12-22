# HDFS 高阶使用

本文介绍 HDFS 服务重启、状态检查、健康检查和副本管理。HDFS 命令以 `hadoop` 用户在 Master 或 Client 节点执行。控制台服务管理入口见[服务管理](/uhadoop/guide/service/index)。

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

## 查看集群状态与 DataNode 信息

执行 `hdfs dfsadmin -report` 查看 HDFS 容量、副本状态和 DataNode 列表。输出中的关键字段如下。

- `Configured Capacity` 和 `Present Capacity` 表示配置容量和当前可用容量。
- `DFS Remaining` 表示 HDFS 剩余可用空间。
- `Under-replicated blocks`、`Corrupt blocks` 和 `Missing blocks` 分别表示副本不足块、损坏块和缺失块的数量。
- `Live datanodes` 列出已注册的 DataNode 及其容量和负载信息。

如果 `Live datanodes` 数量减少，或者 `Under-replicated blocks`、`Corrupt blocks`、`Missing blocks` 数量增加，检查对应节点的服务和磁盘状态。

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

- [HDFS概述](/uhadoop/developer/hdfs/overview)介绍集群角色、端口和访问方式。
- [HDFS 基础使用](/uhadoop/developer/hdfs/basic)介绍常用文件命令和 Web UI 入口。
- [HDFS 开发指南](/uhadoop/developer/hdfs/develop)介绍 WebHDFS、HttpFS 和 Java 客户端访问。
- [HDFS 最佳实践](/uhadoop/developer/hdfs/best-practices)介绍数据均衡、回收站和读写注意事项。
- [HDFS 常见问题](/uhadoop/developer/hdfs/faq)汇总常见问题。
- [服务管理](/uhadoop/guide/service/index)提供控制台服务重启和参数配置入口。
