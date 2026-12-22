# Spark 交互式开发与 Hive 访问

本文介绍 `spark-shell`、`pyspark` 和 `spark-sql` 的使用方法、Spark 访问 Hive 的方式，以及可选的 Spark ThriftServer 和 Hue Spark Notebook。命令以 `hadoop` 用户在 Master 或 Client 节点执行。

## 启动交互式环境

Spark 安装目录为 `/home/hadoop/spark`，`spark-shell`、`pyspark` 和 `spark-sql` 已加入 PATH。交互式任务使用 client 模式，Driver 运行在提交命令的节点，结果直接显示在终端。以下命令以 1 个 Executor、1 核、1G 内存启动。

```bash
spark-shell --master yarn --deploy-mode client --num-executors 1 --executor-cores 1 --executor-memory 1G --driver-memory 1G
pyspark --master yarn --deploy-mode client --num-executors 1 --executor-cores 1 --executor-memory 1G --driver-memory 1G
spark-sql --master yarn --deploy-mode client --num-executors 1 --executor-cores 1 --executor-memory 1g --driver-memory 1g
```

集群的 `spark.master` 默认值为 `yarn`，提交命令中指定 `--master yarn --deploy-mode client` 可以明确使用 YARN client 模式。集群默认的 Driver 和 Executor 资源较大，交互式会话可以按需降低资源。

`spark-sql` 支持通过 `-e` 执行单条 SQL。以下命令列出 Hive 中的数据库。

```bash
spark-sql --master yarn --deploy-mode client --driver-memory 1g --executor-memory 1g --num-executors 1 -e "show databases;"
```

执行结果列出 Hive 中的数据库。

## SparkSession 示例

Spark 3.5 使用 `SparkSession` 编写 Spark SQL 程序。以下 Python 示例创建会话，查询 Hive 数据库并创建一个临时测试表。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("SparkSessionExample").getOrCreate()

spark.sql("SHOW DATABASES").show()

spark.sql("CREATE TABLE IF NOT EXISTS test_spark (id INT, name STRING)")
spark.sql("INSERT INTO test_spark VALUES (1, 'test_ucloud')")
spark.sql("SELECT * FROM test_spark").show()
spark.sql("DROP TABLE test_spark")

spark.stop()
```

以下 Scala 示例创建 `SparkSession` 并执行 SQL。

```scala
import org.apache.spark.sql.SparkSession

val session = SparkSession.builder.appName("SparkSessionExample").getOrCreate()
session.sql("SHOW DATABASES").show()
session.stop()
```

旧版示例中的 `HiveContext` 在 Spark 3.5 中不再使用，改用 `SparkSession`。

## 访问 Hive 表

Spark 的配置目录 `/home/hadoop/spark/conf/` 中已包含 `hive-site.xml`，Spark 读取 Hive 元数据，`spark-sql` 可以直接查询 Hive 表。Hive 中的数据库和表可以通过 `spark.sql(...)` 访问。Hive 组件说明见[Hive 服务概览](/uhadoop/developer/hive/overview)，Hive CLI 和 Beeline 见[Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)。

如果从其他环境部署 Spark 客户端，需要将 `/home/hadoop/conf/` 中的 `core-site.xml`、`hdfs-site.xml` 和 `/home/hadoop/hive/conf/` 中的 `hive-site.xml` 复制到 `/home/hadoop/spark/conf/`，并参考 [Spark FAQ](/uhadoop/user/spark) 检查 `hbase-site.xml`、Hive 依赖 jar 和 `spark-env.sh` 配置。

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

连接后可以执行 `show tables;` 等 SQL。Spark ThriftServer 与 HiveServer2 使用相同的 JDBC 协议，但两者是独立服务。HiveServer2 位于 master2 的 10000 端口，访问 Hive 数据的其他方式见[Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)。

## 在 Hue 中使用 Spark Notebook

Hue 的 Spark Notebook 使用 master1 上的 Livy 0.8.0 服务，服务端口为 8998，服务脚本为 `livyserver`。使用前确认 Livy 服务已启动。Notebook 的操作和 Livy 异常排查见[Hue 基本使用](/uhadoop/developer/hue/usage)和[Hue 用户与运维](/uhadoop/developer/hue/operations)。

## 相关页面

以下页面提供 Spark 的概览、作业提交和运维说明。

- 组件架构、端口和配置路径见[Spark 服务概览](/uhadoop/developer/spark/overview)。
- 作业提交、日志查看和应用打包见[Spark 作业提交](/uhadoop/developer/spark/jobs)。
- HistoryServer、配置项和资源调优见[Spark 运维与调优](/uhadoop/developer/spark/operations)。
- Hive 组件和连接方式见[Hive 服务概览](/uhadoop/developer/hive/overview)和[Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)。
- Hue 中的 Spark Notebook 见[Hue 基本使用](/uhadoop/developer/hue/usage)。
- 常见问题见 [Spark FAQ](/uhadoop/user/spark)。
