# Hive概述

Hive 是 UHadoop 集群中的数据仓库组件，使用类 SQL 语句查询和分析存储在 HDFS 与 HBase 中的数据。UHadoop 集群部署 Hive 3.1.3，运行在 Hadoop 3.3.4 之上，安装目录为 `/home/hadoop/hive`。文中 `uhadoop-******-master1` 和 `uhadoop-******-master2` 表示两个 Master 节点的主机名。

## 组件结构

| 组件 | 部署节点 | 说明 |
| --- | --- | --- |
| HiveServer2 | master2 | 提供 Beeline 和 JDBC 访问，默认端口 10000 |
| Hive Metastore | master1、master2 | 管理 Hive 元数据，默认端口 9083 |
| Hive Client | Master、Client 节点 | `hive` CLI 和 `beeline` 客户端 |
| 元数据库 | master1 | MySQL，存储 Hive 元数据 |

Hive 数据默认存储在 `/user/hive/warehouse`，配置目录为 `/home/hadoop/hive/conf`，日志目录为 `/var/log/hive`。元数据独立管理说明见[元数据管理](/uhadoop/guide/instance/metadb)。

## 执行引擎

Hive 将 SQL 语句转换为 MapReduce、Tez 或 Spark 作业执行。默认执行引擎为 `mr`。集群已安装 Tez 0.10.2 并配置了 Hive on Spark，可以在会话中设置 `hive.execution.engine` 为 `tez` 或 `spark`。引擎切换方法见[Hive 基础使用](/uhadoop/developer/hive/basic)。

## 相关页面

- [Hive 基础使用](/uhadoop/developer/hive/basic)介绍连接方式、SQL 操作和执行引擎切换。
- [Hive 高阶使用](/uhadoop/developer/hive/advanced)介绍服务重启、参数配置、调优和元数据。
- [Hive 开发指南](/uhadoop/developer/hive/develop)介绍 UDF 和 RegexSerDe 开发。
- [Hive 最佳实践](/uhadoop/developer/hive/best-practices)介绍 HBase 外部表和引擎实践建议。
- [Hive 常见问题](/uhadoop/developer/hive/faq)汇总常见问题和排查方法。
- [Hadoop FAQ](/uhadoop/user/hadoop)提供用户侧问题汇总。
