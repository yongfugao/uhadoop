# Spark 基础使用

本文介绍在 UHadoop 集群使用 `spark-submit` 提交作业、使用 Spark Shell、PySpark、Spark SQL 以及查看作业日志。命令以 `hadoop` 用户在 Master 或 Client 节点执行。

## 前提条件

- 集群已安装 Spark，安装目录为 `/home/hadoop/spark`，`spark-submit`、`spark-shell`、`pyspark` 和 `spark-sql` 已加入 PATH。
- 执行 `spark-submit --version` 可以查看 Spark 版本信息。
- 集群访问方式见[集群访问](/uhadoop/developer/access)。

## spark-submit 基本用法

`spark-submit` 的常用参数如下。

| 参数 | 说明 |
| --- | --- |
| `--master yarn` | 将作业提交到 YARN |
| `--deploy-mode client` | Driver 运行在提交作业的节点 |
| `--deploy-mode cluster` | Driver 运行在 YARN ApplicationMaster |
| `--class <主类>` | Java 或 Scala 应用的主类 |
| `--num-executors <数量>` | Executor 数量 |
| `--executor-cores <数量>` | 每个 Executor 使用的 CPU 核数 |
| `--executor-memory <大小>` | 每个 Executor 的内存，例如 `1G` |
| `--driver-memory <大小>` | Driver 的内存，例如 `1G` |
| `--jars <jar列表>` | 额外的依赖 jar，多个 jar 用逗号分隔 |
| `--py-files <文件列表>` | Python 应用依赖的 zip 或 py 文件 |
| `--files <文件列表>` | 分发到各节点的文件 |

集群的 `spark-defaults.conf` 中配置了较大的默认资源，`spark.driver.memory` 默认值为 `8g`，`spark.executor.memory` 默认值为 `4g`，`spark.executor.cores` 默认值为 `4`，`spark.driver.cores` 默认值为 `2`。提交作业时传入的参数会覆盖对应的默认值。小规格集群和测试任务需要降低 Driver 和 Executor 资源。完整默认配置见[Spark 高阶使用](/uhadoop/developer/spark/advanced)。

### 提交示例

以下命令以 client 模式提交 Spark 自带的 Python Pi 示例，资源设置为 1 个 Executor、1 核、1G 内存。

```bash
spark-submit --master yarn --deploy-mode client --num-executors 1 --executor-cores 1 --executor-memory 1G --driver-memory 1G /home/hadoop/spark/examples/src/main/python/pi.py 10
```

命令执行完成后，输出中包含 `Pi is roughly 3.141120` 一行，计算结果随随机采样略有差异。

Scala 和 Java 示例位于 `/home/hadoop/spark/examples/jars/spark-examples_2.12-3.5.3.jar`。以 cluster 模式提交 SparkPi 示例如下。

```bash
spark-submit --master yarn --deploy-mode cluster --class org.apache.spark.examples.SparkPi --num-executors 1 --executor-cores 1 --executor-memory 1G --driver-memory 1G /home/hadoop/spark/examples/jars/spark-examples_2.12-3.5.3.jar 10
```

### 选择部署模式

`--deploy-mode` 决定 Driver 的运行位置，可以根据作业场景选择。

- client 模式将 Driver 运行在提交作业的节点。作业输出直接打印到终端，适合调试和交互式任务。提交命令后客户端需要保持连接，直到作业结束。
- cluster 模式将 Driver 运行在 YARN ApplicationMaster 中。客户端提交作业后可以断开连接，适合生产作业。标准输出和错误信息写入 YARN 日志，需要到日志中查看。

Spark 3.5 使用 `--master yarn --deploy-mode client` 或 `--master yarn --deploy-mode cluster` 指定部署模式。

## Spark Shell 与 RDD 基础操作

使用 `spark-shell` 进入 Scala 交互式环境，以下命令以 1 个 Executor、1 核、1G 内存启动。

```bash
spark-shell --master yarn --deploy-mode client --num-executors 1 --executor-cores 1 --executor-memory 1G --driver-memory 1G
```

准备测试文件并上传到 HDFS 后，可以使用 RDD API 统计词频。

```bash
echo "hello spark" > /tmp/spark_word.txt
hadoop fs -put -f /tmp/spark_word.txt /tmp/spark_word.txt
```

```scala
val rdd = sc.textFile("hdfs://Ucluster/tmp/spark_word.txt")
val count = rdd.flatMap(_.split(" ")).map((_, 1)).reduceByKey(_ + _).collect()
println(count.mkString(","))
```

执行完成后输出中包含 `(hello,1)` 和 `(spark,1)`。测试结束后可以使用 `hadoop fs -rm -skipTrash /tmp/spark_word.txt` 删除测试文件。

## PySpark 基础使用

使用 `pyspark` 进入 Python 交互式环境。

```bash
pyspark --master yarn --deploy-mode client --num-executors 1 --executor-cores 1 --executor-memory 1G --driver-memory 1G
```

以下示例使用 PySpark 读取 HDFS 文件并统计词频。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("PySparkExample").getOrCreate()
lines = spark.sparkContext.textFile("hdfs://Ucluster/tmp/spark_word.txt")
counts = lines.flatMap(lambda line: line.split(" ")).map(lambda word: (word, 1)).reduceByKey(lambda a, b: a + b)
print(counts.collect())
spark.stop()
```

## Spark SQL

`spark-sql` 支持通过 `-e` 执行单条 SQL，以下命令列出 Hive 中的数据库。

```bash
spark-sql --master yarn --deploy-mode client --driver-memory 1g --executor-memory 1g --num-executors 1 -e "show databases;"
```

Spark 配置目录中已包含 `hive-site.xml`，`spark-sql` 可以直接查询 Hive 表。SparkSession 和 Hive 访问说明见[Spark 开发指南](/uhadoop/developer/spark/develop)。

## 查看作业日志

YARN 应用列表、状态和日志的查看命令见[YARN概述](/uhadoop/developer/yarn/overview)。常用命令如下。

- 执行 `yarn application -list` 查看正在运行的作业。
- 执行 `yarn application -status <appId>` 查看指定作业的状态。
- 执行 `yarn logs -applicationId <appId>` 查看指定作业的日志。

YARN 日志聚合目录为 `hdfs://Ucluster/var/log/hadoop-yarn/apps/<user>/logs`，其中 `<user>` 为提交作业的用户名。Spark 的事件日志保存在 `hdfs://Ucluster/var/log/spark`。

Spark HistoryServer 部署在 master2 的 18080 端口，可以查看已结束作业的详情。Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)，也可以通过 `http://uhadoop-******-master2:18080/api/v1/applications` 获取应用列表。HistoryServer 的启停见[Spark 高阶使用](/uhadoop/developer/spark/advanced)。

## 相关页面

- [Spark概述](/uhadoop/developer/spark/overview)介绍组件架构、运行方式和集成。
- [Spark 开发指南](/uhadoop/developer/spark/develop)介绍 SparkSession、Hive 访问和应用打包。
- [Spark 高阶使用](/uhadoop/developer/spark/advanced)介绍 HistoryServer、配置项和 ThriftServer。
- [Spark 最佳实践](/uhadoop/developer/spark/best-practices)介绍资源规划、日志清理和排查要点。
- [Spark 常见问题](/uhadoop/developer/spark/faq)汇总常见问题。
- [YARN概述](/uhadoop/developer/yarn/overview)介绍 YARN 作业和日志查看命令。
- [Spark FAQ](/uhadoop/user/spark)提供用户侧问题汇总。
