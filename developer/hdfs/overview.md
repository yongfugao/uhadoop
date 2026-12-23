# HDFS概述

HDFS 是 UHadoop 集群中的分布式文件系统，适合存储海量文件并提供高吞吐的数据访问。Hadoop 框架集群同时部署 HDFS 和 YARN，HDFS 框架集群只部署 HDFS 用作存储集群，计算框架集群只部署 YARN。集群框架的说明见[集群创建](/uhadoop/guide/instance/create)。

## 架构

HDFS 采用主从架构。NameNode 负责管理文件系统元数据和数据块映射，DataNode 负责存储数据块。UHadoop 的 Master 节点部署两个 NameNode，通过 JournalNode 共享编辑日志，ZKFC 负责主备切换。Core1 节点还部署 ZooKeeper 和 JournalNode。

Core 节点运行 DataNode 并存储数据，Task 节点只执行计算任务，不存储数据。Client 节点提供 HDFS 客户端访问环境。集群默认文件系统为 `hdfs://Ucluster`，客户端通过该地址访问 HDFS，不需要指定具体 NameNode 地址。文中 `uhadoop-******-master1` 和 `uhadoop-******-master2` 表示两个 Master 节点主机名。

## 基本概念

- NameNode：管理 HDFS 目录树、文件元数据和数据块映射。两个 Master 节点上的 NameNode 一主一备。
- DataNode：存储数据块并执行数据读写，默认每个文件保存 3 个副本。
- JournalNode：NameNode 共享编辑日志，用于主备同步。
- ZKFC：监控 NameNode 状态并完成自动主备切换。
- Client：通过 `hadoop fs`、WebHDFS、HttpFS 或 Java API 访问 HDFS。
- Block：HDFS 存储数据的基本单位，文件被切分为多个数据块保存。

完整端口见[端口配置](/uhadoop/port)，访问方式见[集群访问](/uhadoop/developer/access)和[服务WebUI接入指南](/uhadoop/developer/webui)。

## 相关页面

- [HDFS 基础使用](/uhadoop/developer/hdfs/basic)介绍常用文件命令和 Web UI 入口。
- [HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)介绍服务重启、数据均衡、DFSAdmin 命令和副本管理。
- [HDFS 开发指南](/uhadoop/developer/hdfs/develop)介绍 Java 客户端、WebHDFS 和 HttpFS。
- [HDFS 最佳实践](/uhadoop/developer/hdfs/best-practices)介绍回收站和读写注意事项。
- [HDFS 常见问题](/uhadoop/developer/hdfs/faq)汇总常见问题。
- [Hadoop FAQ](/uhadoop/user/hadoop)提供用户侧问题汇总。
