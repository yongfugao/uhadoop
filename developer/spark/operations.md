# Spark 运维与调优

本文介绍 Spark HistoryServer 的启停、日志查看、`spark-defaults.conf` 配置项和资源调优。控制台服务管理入口见[服务管理](/uhadoop/guide/service/index)。

## 启停 HistoryServer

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

HistoryServer 启动后，通过 master2 的 18080 端口访问 Web UI，访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。通过 API `http://uhadoop-******-master2:18080/api/v1/applications` 可以获取应用列表。

## 配置 spark-defaults.conf

Spark 默认配置文件为 `/home/hadoop/spark/conf/spark-defaults.conf`。修改配置后，重新提交的作业使用新配置。正在运行的作业和交互式会话需要重启后生效。需要重启 Spark 相关服务时，优先在控制台[服务管理](/uhadoop/guide/service/index)页面操作。

`spark-defaults.conf` 中的主要默认值如下。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `spark.master` | `yarn` | 默认提交到 YARN |
| `spark.driver.memory` | `8g` | Driver 内存 |
| `spark.driver.cores` | `2` | Driver 核数 |
| `spark.executor.memory` | `4g` | 每个 Executor 的内存 |
| `spark.executor.cores` | `4` | 每个 Executor 的核数 |
| `spark.dynamicAllocation.minExecutors` | `1` | 动态资源分配的最小 Executor 数 |
| `spark.dynamicAllocation.maxExecutors` | `200` | 动态资源分配的最大 Executor 数 |
| `spark.shuffle.service.enabled` | `true` | 启用外部 Shuffle 服务 |
| `spark.shuffle.service.port` | `7337` | 外部 Shuffle 服务端口 |

`spark-defaults.conf` 中还包含自适应执行相关参数，具体值以文件内容为准。`spark-submit` 传入的 `--driver-memory`、`--executor-memory`、`--executor-cores`、`--num-executors` 等参数覆盖对应默认值。小规格集群和测试任务需要降低 Driver 和 Executor 资源，避免申请不到资源或影响其他作业。

## 资源调优

集群默认的 Driver 内存为 `8g`，每个 Executor 内存为 `4g`，每个 Executor 使用 `4` 个核，适合资源充足的正式集群。提交作业时根据数据量和队列资源调整参数，测试任务可以参考[Spark 作业提交](/uhadoop/developer/spark/jobs)中的 Pi 示意配置。

集群配置了动态资源分配和外部 Shuffle 服务，动态资源分配的 Executor 数量范围为 1 到 200，Shuffle 服务端口为 `7337`。调整 Executor 资源时同时考虑动态资源分配的最小和最大范围，以及 YARN 队列的可用资源。YARN 资源说明见[YARN 服务概览](/uhadoop/developer/yarn/overview)和[YARN 运维管理](/uhadoop/developer/yarn/operations)。

## 日志查看

YARN 应用的日志通过 `yarn logs -applicationId <appId>` 查看，聚合日志目录为 `hdfs://Ucluster/var/log/hadoop-yarn/apps/<user>/logs`。查看命令和日志说明见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)。

Spark 事件日志保存在 `hdfs://Ucluster/var/log/spark`，通过 master2 上 18080 端口的 HistoryServer 查看。Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)，HistoryServer 的 API 为 `http://uhadoop-******-master2:18080/api/v1/applications`。

HDFS 中 `/var/log/spark` 占用空间较大时的清理方法见[集群使用](/uhadoop/user/general)。

## Livy 与 Hue Notebook

Livy 0.8.0 安装目录为 `/home/hadoop/livy`，运行在 master1 的 8998 端口，服务脚本为 `livyserver`。Hue 的 Spark Notebook 通过 Livy 提交 Spark 作业。Livy 的开启、重启和异常进程处理见 [Hue FAQ](/uhadoop/user/hue)，Hue 相关操作见[Hue 用户与运维](/uhadoop/developer/hue/operations)。

## 常见问题

以下问题在 Spark 使用中比较常见，详细排查步骤见 [Spark FAQ](/uhadoop/user/spark) 和[集群使用](/uhadoop/user/general)。

- `spark-sql` 无法访问 Hive 表时，检查 `/home/hadoop/spark/conf/hive-site.xml` 和相关 Hive 依赖配置，参考 [Spark FAQ](/uhadoop/user/spark)。
- HistoryServer 没有显示作业时，检查 `spark.eventLog.enabled`、`spark.eventLog.dir` 和 HistoryServer 是否运行，参考 [Spark FAQ](/uhadoop/user/spark)。
- 使用 Spark 连接数据库提示 `java.sql.SQLException` 时，检查数据库驱动 jar 与数据库版本是否匹配，参考 [Spark FAQ](/uhadoop/user/spark)。
- HDFS 中 `/var/log/spark` 占用空间较大时，按[集群使用](/uhadoop/user/general)中的方法清理。
- Hue 提示 `The app won't work without a running Livy Spark Server` 时，检查 Livy 服务和进程，参考 [Hue FAQ](/uhadoop/user/hue)。

## 相关页面

以下页面提供 Spark 的概览、作业提交和交互式开发说明。

- 组件架构、端口和配置路径见[Spark 服务概览](/uhadoop/developer/spark/overview)。
- 作业提交、日志查看和应用打包见[Spark 作业提交](/uhadoop/developer/spark/jobs)。
- 交互式环境、Spark SQL 和 Hive 访问见[Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)。
- YARN 作业和运维见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)和[YARN 运维管理](/uhadoop/developer/yarn/operations)。
- 常见问题见 [Spark FAQ](/uhadoop/user/spark)和[集群使用](/uhadoop/user/general)。
