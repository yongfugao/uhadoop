# Spark 最佳实践

本文汇总 Spark 资源规划、日志清理和常见排查要点。命令以 `hadoop` 用户在 Master 或 Client 节点执行。

## 资源规划

集群默认的 Driver 内存为 `8g`，每个 Executor 内存为 `4g`，每个 Executor 使用 `4` 个核，适合资源充足的正式集群。提交作业时根据数据量和队列资源调整参数，测试任务可以参考[Spark 基础使用](/uhadoop/developer/spark/basic)中的 Pi 示例配置。

`spark-defaults.conf` 中配置了动态资源分配的最小和最大 Executor 数，范围为 1 到 200，并开启了外部 Shuffle 服务，端口为 `7337`。动态资源分配默认未开启，需要时在提交作业时设置 `spark.dynamicAllocation.enabled=true`。调整 Executor 资源时同时考虑动态资源分配的最小和最大范围，以及 YARN 队列的可用资源。YARN 资源和队列说明见[YARN资源配置](/uhadoop/developer/yarn/resources)和[YARN队列管理](/uhadoop/developer/yarn/queues)。

集群默认开启 Spark SQL 自适应执行和 Shuffle 分区合并，Shuffle 默认分区数为 `200`，倾斜 Join 优化默认关闭。数据量较小时可以降低 `spark.sql.shuffle.partitions` 减少任务数量；数据倾斜时可以在提交作业时设置 `spark.sql.adaptive.skewJoin.enabled=true`，并结合业务调整并行度。`spark-submit` 传入的资源参数会覆盖对应的默认值。小规格集群和测试任务需要降低 Driver 和 Executor 资源，避免申请不到资源或影响其他作业。完整默认值见[Spark 高阶使用](/uhadoop/developer/spark/advanced)。

## 日志与清理

YARN 应用的日志通过 `yarn logs -applicationId <appId>` 查看，聚合日志目录为 `hdfs://Ucluster/var/log/hadoop-yarn/apps/<user>/logs`。查看命令和日志说明见[YARN概述](/uhadoop/developer/yarn/overview)。

Spark 事件日志保存在 `hdfs://Ucluster/var/log/spark`，通过 master2 上 18080 端口的 HistoryServer 查看。Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)，HistoryServer 的 API 为 `http://uhadoop-******-master2:18080/api/v1/applications`。

HDFS 中 `/var/log/spark` 占用空间较大时，清理方法见[集群使用](/uhadoop/user/general)。HistoryServer 配置项和启停命令见[Spark 高阶使用](/uhadoop/developer/spark/advanced)。

## 排查要点

- `spark-sql` 无法访问 Hive 表时，检查 `/home/hadoop/spark/conf/hive-site.xml` 和相关 Hive 依赖配置，参考[Spark 常见问题](/uhadoop/developer/spark/faq)。
- HistoryServer 没有显示作业时，检查 `spark.eventLog.enabled`、`spark.eventLog.dir` 和 HistoryServer 是否运行，参考[Spark 常见问题](/uhadoop/developer/spark/faq)。
- 使用 Spark 连接数据库提示 `java.sql.SQLException` 时，检查数据库驱动 jar 与数据库版本是否匹配，参考[Spark 常见问题](/uhadoop/developer/spark/faq)。
- HDFS 中 `/var/log/spark` 占用空间较大时，按[集群使用](/uhadoop/user/general)中的方法清理。
- Hue 提示 `The app won't work without a running Livy Spark Server` 时，检查 Livy 服务和进程，参考[Hue 常见问题](/uhadoop/developer/hue/faq)。

## 相关页面

- [Spark概述](/uhadoop/developer/spark/overview)介绍组件架构、运行方式和集成。
- [Spark 基础使用](/uhadoop/developer/spark/basic)介绍作业提交、交互式环境和日志查看。
- [Spark 开发指南](/uhadoop/developer/spark/develop)介绍 SparkSession、Hive 访问和应用打包。
- [Spark 高阶使用](/uhadoop/developer/spark/advanced)介绍 HistoryServer、配置项和 ThriftServer。
- [Spark 常见问题](/uhadoop/developer/spark/faq)汇总常见问题。
- [YARN概述](/uhadoop/developer/yarn/overview)和[集群使用](/uhadoop/user/general)介绍相关组件和运维说明。
- [Spark FAQ](/uhadoop/user/spark)提供用户侧问题汇总。
