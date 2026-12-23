# Spark 高阶使用

本文介绍 Spark HistoryServer、`spark-defaults.conf` 配置、Spark ThriftServer 以及 Livy 与 Hue Notebook。控制台服务管理入口见[服务管理](/uhadoop/guide/service/index)。

## HistoryServer 启停与配置

Spark HistoryServer 部署在 master2 上，Web 端口为 18080，事件日志保存在 HDFS 目录 `hdfs://Ucluster/var/log/spark`。HistoryServer 读取事件日志，展示已结束作业的详情和日志。

`spark-defaults.conf` 中与 HistoryServer 相关的配置如下。

| 参数 | 当前配置值 | 说明 |
| --- | --- | --- |
| `spark.eventLog.enabled` | `true` | 开启事件日志 |
| `spark.eventLog.dir` | `hdfs://Ucluster/var/log/spark` | 事件日志的 HDFS 目录 |
| `spark.history.ui.port` | `18080` | HistoryServer Web 端口 |
| `spark.yarn.historyServer.address` | `uhadoop-******-master2:18080` | HistoryServer 地址 |

在 master2 上以 `hadoop` 用户执行以下命令启动或停止 HistoryServer。

```bash
/home/hadoop/spark/sbin/start-history-server.sh
/home/hadoop/spark/sbin/stop-history-server.sh
```

HistoryServer 启动后，通过 master2 的 18080 端口访问 Web UI，访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。通过 API `http://uhadoop-******-master2:18080/api/v1/applications` 可以获取应用列表。存量集群未配置 HistoryServer 时，排查和配置步骤见[Spark 常见问题](/uhadoop/developer/spark/faq)。

## 配置 spark-defaults.conf

Spark 默认配置文件为 `/home/hadoop/spark/conf/spark-defaults.conf`。修改配置后，重新提交的作业使用新配置。正在运行的作业和交互式会话需要重启后生效。需要重启 Spark 相关服务时，优先在控制台[服务管理](/uhadoop/guide/service/index)页面操作。

`spark-defaults.conf` 中的主要默认值如下。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `spark.master` | `yarn` | 默认提交到 YARN |
| `spark.driver.memory` | `8g` | Driver 内存 |
| `spark.driver.cores` | `2` | Driver 核数 |
| `spark.driver.memoryOverhead` | `2g` | Driver 堆外内存 |
| `spark.executor.memory` | `4g` | 每个 Executor 的内存 |
| `spark.executor.cores` | `4` | 每个 Executor 的核数 |
| `spark.dynamicAllocation.minExecutors` | `1` | 动态资源分配的最小 Executor 数 |
| `spark.dynamicAllocation.maxExecutors` | `200` | 动态资源分配的最大 Executor 数 |
| `spark.dynamicAllocation.enabled` | 未配置，默认关闭 | 开启后启用动态资源分配 |
| `spark.shuffle.service.enabled` | `true` | 启用外部 Shuffle 服务 |
| `spark.shuffle.service.port` | `7337` | 外部 Shuffle 服务端口 |
| `spark.sql.shuffle.partitions` | `200` | Shuffle 默认分区数 |
| `spark.sql.adaptive.enabled` | `true` | 开启 Spark SQL 自适应执行 |
| `spark.sql.adaptive.coalescePartitions.enabled` | `true` | 开启 Shuffle 分区合并 |
| `spark.sql.adaptive.skewJoin.enabled` | `false` | 倾斜 Join 优化，按需开启 |

`spark-defaults.conf` 中默认开启 Spark SQL 自适应执行和 Shuffle 分区合并，倾斜 Join 优化默认关闭，可以根据数据量和数据倾斜情况在提交作业时覆盖。`spark-submit` 传入的 `--driver-memory`、`--executor-memory`、`--executor-cores`、`--num-executors` 等参数覆盖对应默认值。小规格集群和测试任务需要降低 Driver 和 Executor 资源，避免申请不到资源或影响其他作业。

## 使用 Spark ThriftServer（可选）

Spark ThriftServer 为可选组件，需要时使用 `/home/hadoop/spark/sbin/start-thriftserver.sh` 启动。以下示例在 master1 上将端口设置为 `10016`，避免与其他服务端口冲突。启动前确认该端口未被占用。

```bash
/home/hadoop/spark/sbin/start-thriftserver.sh \
  --hiveconf hive.server2.thrift.port=10016 \
  --hiveconf hive.server2.thrift.bind.host=$(hostname) \
  --supervise
```

启动后使用 Beeline 连接，用户名和密码可以为空。

```bash
beeline -u 'jdbc:hive2://uhadoop-******-master1:10016/default'
```

连接后可以执行 `show tables;` 等 SQL。Spark ThriftServer 与 HiveServer2 使用相同的 JDBC 协议，但两者是独立服务。HiveServer2 位于 master2 的 10000 端口，访问 Hive 数据的其他方式见[Hive 基础使用](/uhadoop/developer/hive/basic)。

## Livy 与 Hue Notebook

Livy 安装目录为 `/home/hadoop/livy`，运行在 master1 的 8998 端口，服务脚本为 `livyserver`。Hue 的 Spark Notebook 通过 Livy 提交 Spark 作业。Livy 的开启、重启和异常进程处理见[Hue 常见问题](/uhadoop/developer/hue/faq)，Hue 相关操作见[Hue 基础使用](/uhadoop/developer/hue/basic)。

## 相关页面

- [Spark概述](/uhadoop/developer/spark/overview)介绍组件架构、运行方式和集成。
- [Spark 基础使用](/uhadoop/developer/spark/basic)介绍作业提交、交互式环境和日志查看。
- [Spark 开发指南](/uhadoop/developer/spark/develop)介绍 SparkSession、Hive 访问和应用打包。
- [Spark 最佳实践](/uhadoop/developer/spark/best-practices)介绍资源规划、日志清理和排查要点。
- [Spark 常见问题](/uhadoop/developer/spark/faq)汇总常见问题。
- [服务管理](/uhadoop/guide/service/index)和[服务WebUI接入指南](/uhadoop/developer/webui)提供控制台访问入口。
- [Spark FAQ](/uhadoop/user/spark)提供用户侧问题汇总。
