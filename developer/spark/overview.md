# Spark概述

Spark 是 UHadoop 集群中的分布式计算组件，用于批处理、交互式查询、SQL 分析和流处理。UHadoop 集群部署 Spark 3.5.3，使用 Scala 2.12.18 和 Java 8，安装目录为 `/home/hadoop/spark`。

## 架构与运行方式

Spark 采用 Spark on YARN 方式运行，`spark-defaults.conf` 中默认配置 `spark.master=yarn`。集群不提供 Spark Standalone 模式。作业由 Driver、Executor 和 ApplicationMaster 组成，Driver 负责作业调度，Executor 执行任务，YARN 负责资源分配。

集群提供 `spark-submit`、`spark-shell`、`pyspark` 和 `spark-sql` 命令。Spark HistoryServer 部署在 master2 的 18080 端口，用于查看作业历史；Livy 部署在 master1 的 8998 端口，供 Hue 的 Spark Notebook 使用。完整端口见[端口配置](/uhadoop/port)。

Spark 配置目录中已包含 Hive 的 `hive-site.xml`，可以直接读取 Hive 元数据并查询 Hive 表。Hive 说明见[Hive概述](/uhadoop/developer/hive/overview)。

## 使用场景

- 批处理：使用 Spark Core、Spark SQL 处理 HDFS、Hive 等数据源的大规模数据。
- SQL 分析：使用 `spark-sql` 或 SparkSession 执行结构化数据查询，也可以访问 Hive 表。
- 交互式开发：使用 `spark-shell` 或 `pyspark` 进行交互式调试。
- 流处理：使用 Structured Streaming 处理流式数据。
- 机器学习：使用 MLlib 进行模型训练和预测。

## 相关页面

- [Spark 基础使用](/uhadoop/developer/spark/basic)介绍作业提交、交互式环境和日志查看。
- [Spark 开发指南](/uhadoop/developer/spark/develop)介绍 SparkSession、Hive 访问和应用打包。
- [Spark 高阶使用](/uhadoop/developer/spark/advanced)介绍 HistoryServer、配置项和 ThriftServer。
- [Spark 最佳实践](/uhadoop/developer/spark/best-practices)介绍资源规划、日志清理和排查要点。
- [Spark 常见问题](/uhadoop/developer/spark/faq)汇总常见问题和排查方法。
- [YARN概述](/uhadoop/developer/yarn/overview)和[Hive概述](/uhadoop/developer/hive/overview)介绍相关组件。
- [Spark FAQ](/uhadoop/user/spark)提供用户侧问题汇总。
