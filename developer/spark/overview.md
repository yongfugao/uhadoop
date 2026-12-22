# Spark 服务概览

Spark 是 UHadoop 集群中的分布式计算组件，用于批处理、交互式查询和 SQL 分析。UHadoop 集群部署 Spark 3.5.3，使用 Scala 2.12.18 和 Java 8。Spark 运行在 YARN 上。文中 `uhadoop-******-master1` 和 `uhadoop-******-master2` 表示两个 Master 节点主机名，`******` 为实际集群标识。

## 运行方式与部署

Spark 安装目录为 `/home/hadoop/spark`。相关命令以 `hadoop` 用户在 Master 或 Client 节点执行。集群访问方式见[集群访问](/uhadoop/developer/access)，Client 节点说明见[客户端管理](/uhadoop/guide/client/index)。

`spark-defaults.conf` 中默认配置 `spark.master yarn`，Spark 作业提交到 YARN，由 YARN 分配资源并运行 Driver 和 Executor。集群不提供 Spark Standalone 模式。YARN 角色和资源说明见[YARN 服务概览](/uhadoop/developer/yarn/overview)和[YARN 运维管理](/uhadoop/developer/yarn/operations)。

集群提供 `spark-submit`、`spark-shell`、`pyspark` 和 `spark-sql` 命令。执行 `spark-submit --version` 可以查看 Spark 版本信息。`spark-defaults.conf` 中已配置动态资源分配和自适应执行参数，提交作业时传入的资源参数会覆盖对应的默认值。完整配置说明见[Spark 运维与调优](/uhadoop/developer/spark/operations)。

## 服务与端口

Spark 相关服务和默认端口如下。完整端口列表见[端口配置](/uhadoop/port)。

| 服务 | 部署节点 | 默认端口 | 说明 |
| --- | --- | --- | --- |
| Spark HistoryServer | master2 | 18080 | Spark 作业历史页面和 REST API |
| Livy | master1 | 8998 | Hue Spark Notebook 使用的 Livy 服务 |

HistoryServer 读取事件日志目录 `hdfs://Ucluster/var/log/spark` 中的事件日志，展示作业历史和日志。通过 master2 的 18080 端口访问 HistoryServer Web UI，访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。HistoryServer 的 API 地址为 `http://uhadoop-******-master2:18080/api/v1/applications`。

Livy 版本为 0.8.0，安装目录为 `/home/hadoop/livy`，服务脚本名为 `livyserver`。Hue 的 Spark Notebook 通过 Livy 提交 Spark 作业，使用方法见[Hue 基本使用](/uhadoop/developer/hue/usage)。

## 配置与路径

| 项目 | 路径 | 说明 |
| --- | --- | --- |
| 安装目录 | `/home/hadoop/spark` | Spark 3.5.3 安装目录 |
| 配置文件 | `/home/hadoop/spark/conf/spark-defaults.conf` | Spark 默认配置 |
| Hive 配置 | `/home/hadoop/spark/conf/hive-site.xml` | 用于访问 Hive 元数据 |
| 示例程序 | `/home/hadoop/spark/examples/jars/spark-examples_2.12-3.5.3.jar` | Scala 和 Java 示例 |
| Python 示例 | `/home/hadoop/spark/examples/src/main/python/pi.py` | PySpark 示例程序 |
| 示例资源 | `/home/hadoop/spark/examples/src/main/resources/` | 示例数据文件目录 |
| 事件日志 | `hdfs://Ucluster/var/log/spark` | HistoryServer 读取的日志目录 |
| HistoryServer 脚本 | `/home/hadoop/spark/sbin/start-history-server.sh` | 启动 HistoryServer |
| ThriftServer 脚本 | `/home/hadoop/spark/sbin/start-thriftserver.sh` | 启动 Spark ThriftServer |
| Livy 目录 | `/home/hadoop/livy` | Livy 0.8.0 安装目录 |

## 与 Hive 和 Hue 的集成

Spark 的配置目录中已包含 `hive-site.xml`，Spark 可以直接读取 Hive 元数据。`spark-sql` 可以列出 Hive 数据库并查询 Hive 表，使用方法见[Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)。Hive 组件说明见[Hive 服务概览](/uhadoop/developer/hive/overview)。

Hue 的 Spark Notebook 通过 master1 上的 Livy 服务提交 Spark 作业。如果 Hue 页面提示 Livy 服务未运行，排查方法见[Hue 用户与运维](/uhadoop/developer/hue/operations)和 [Hue FAQ](/uhadoop/user/hue)。

## 相关页面

以下页面提供 Spark 的使用和运维说明。

- 作业提交、日志查看和应用打包见[Spark 作业提交](/uhadoop/developer/spark/jobs)。
- 交互式环境、Spark SQL 和 Hive 访问见[Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)。
- HistoryServer、配置项和资源调优见[Spark 运维与调优](/uhadoop/developer/spark/operations)。
- YARN 角色和作业见[YARN 服务概览](/uhadoop/developer/yarn/overview)和[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)。
- Spark HistoryServer 和 Hue 访问见[服务WebUI接入指南](/uhadoop/developer/webui)。
- Hive 组件说明见[Hive 服务概览](/uhadoop/developer/hive/overview)。
- Hue 中的 Spark Notebook 见[Hue 基本使用](/uhadoop/developer/hue/usage)。
- 常见问题见 [Spark FAQ](/uhadoop/user/spark)。
