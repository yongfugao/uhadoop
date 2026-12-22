# HDFS概述

HDFS 是 UHadoop 集群中的分布式文件系统，用于存储集群数据。Hadoop 框架集群同时部署 HDFS 和 YARN，适合存储和计算在同一集群的场景。HDFS 框架集群只部署 HDFS，用作存储集群。计算框架集群只部署 YARN，不部署 HDFS。集群框架的说明见[集群创建](/uhadoop/guide/instance/create)。

## 集群角色与部署

UHadoop 的 Master、Core、Task 节点承担不同的 HDFS 角色。文中 `uhadoop-******-master1` 和 `uhadoop-******-master2` 表示两个 Master 节点的主机名，`******` 为实际集群标识。

- Master 节点：一个集群有两个 Master 节点，一主一备用于高可用。master1 和 master2 上运行 NameNode、ZKFC、JournalNode、HttpFS 等管理服务。
- Core 节点：存储 HDFS 数据，运行 DataNode。HDFS 默认副本数为 3，因此 Core 节点最少需要 3 个。Core1 节点还部署 ZooKeeper 和 JournalNode。
- Task 节点：只执行计算任务，不存储 HDFS 数据。
- Client 节点：通过控制台创建，安装 HDFS、YARN、Hive、HBase 等客户端。Client 节点是推荐的集群访问方式，见[集群访问](/uhadoop/developer/access)和[客户端管理](/uhadoop/guide/client/index)。

## NameNode 高可用

集群默认文件系统由 `fs.defaultFS=hdfs://Ucluster` 指定。`dfs.nameservices=Ucluster` 定义命名服务 `Ucluster`，`dfs.ha.namenodes.Ucluster=nn1,nn2` 定义两个 NameNode。

两个 NameNode 分别运行在 master1 和 master2 上，同一时刻只有一个处于 Active 状态，另一个处于 Standby 状态。NameNode 通过 JournalNode 共享编辑日志，ZKFC 监控 NameNode 状态并在故障时完成主备切换。

客户端和应用程序使用 `hdfs://Ucluster/path` 访问文件，不需要指定当前 Active 的 Master 地址。客户端会自动完成主备切换，不要在应用程序中写死 Master 节点 IP。

## 服务与端口

HDFS 相关服务和默认端口如下。完整端口列表见[端口配置](/uhadoop/port)。

| 服务 | 部署节点 | 默认端口 | 说明 |
| --- | --- | --- | --- |
| NameNode RPC | master1、master2 | 8020 | HDFS 客户端 RPC 地址 |
| NameNode HTTP | master1、master2 | 50070 | HDFS Web UI 和 WebHDFS 入口 |
| DataNode 数据端口 | Core 节点 | 50010 | 数据读写 |
| DataNode HTTP | Core 节点 | 50075 | WebHDFS 重定向后的数据节点端口 |
| JournalNode RPC | master1、master2、Core1 | 8485 | NameNode 编辑日志共享 |
| JournalNode HTTP | master1、master2、Core1 | 8480 | JournalNode HTTP 页面 |
| ZKFC | master1、master2 | 8019 | NameNode 主备切换控制 |
| HttpFS | master1、master2 | 14000 | HttpFS REST 接口 |
| 默认副本数 | 集群默认 | 3 | HDFS 文件默认保存 3 个副本 |

## 访问方式

UHadoop 提供客户端节点和 SSH 两种访问方式，优先使用客户端节点，见[集群访问](/uhadoop/developer/access)。在 Master 或 Client 节点上，以 `hadoop` 用户执行 `hadoop fs`、`hdfs dfs`、`hdfs dfsadmin` 等命令。

HDFS Web UI 部署在 master1 和 master2 的 50070 端口，访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。查看 NameNode 当前是 Active 还是 Standby，使用 `hdfs haadmin -getAllServiceState`，见[HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)。

## 相关页面

- [HDFS 基础使用](/uhadoop/developer/hdfs/basic)介绍常用文件命令和 Web UI 入口。
- [HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)介绍服务重启、状态检查和副本调整。
- [HDFS 开发指南](/uhadoop/developer/hdfs/develop)介绍 WebHDFS、HttpFS 和 Java 客户端访问。
- [HDFS 最佳实践](/uhadoop/developer/hdfs/best-practices)介绍数据均衡、回收站配置和读写注意事项。
- [HDFS 常见问题](/uhadoop/developer/hdfs/faq)汇总常见问题和排查方法。
- [Hadoop FAQ](/uhadoop/user/hadoop)提供用户侧问题汇总。
