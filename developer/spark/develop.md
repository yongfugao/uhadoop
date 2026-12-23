# Spark 开发指南

本文介绍 SparkSession 示例、Spark 访问 Hive 表的方式，以及 Java、Scala 和 Python 应用的打包方法。命令以 `hadoop` 用户在 Master 或 Client 节点执行。

## SparkSession 示例

使用 `SparkSession` 编写 Spark SQL 程序。以下 Python 示例创建会话，查询 Hive 数据库并创建一个临时测试表。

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

## 访问 Hive 表

Spark 的配置目录 `/home/hadoop/spark/conf/` 中已包含 `hive-site.xml`，Spark 读取 Hive 元数据，`spark-sql` 可以直接查询 Hive 表。Hive 中的数据库和表可以通过 `spark.sql(...)` 访问。Hive 组件说明见[Hive概述](/uhadoop/developer/hive/overview)，Hive 连接方式见[Hive 基础使用](/uhadoop/developer/hive/basic)。

如果从其他环境部署 Spark 客户端，需要将 `/home/hadoop/conf/` 中的 `core-site.xml`、`hdfs-site.xml` 和 `/home/hadoop/hive/conf/` 中的 `hive-site.xml` 复制到 `/home/hadoop/spark/conf/`，并参考[Spark 常见问题](/uhadoop/developer/spark/faq)检查 `hbase-site.xml`、Hive 依赖 jar 和 `spark-env.sh` 配置。

## 打包 Java 和 Scala 应用

Java 和 Scala 应用使用 Maven 或 SBT 构建。依赖的 Spark 版本和 Scala 版本应与集群一致，可通过 `spark-submit --version` 查看。集群已提供 Spark 依赖，打包时使用 `provided` 作用域。Maven 依赖示例如下，将 `spark.version` 和 `scala.binary.version` 设置为集群实际版本。

```xml
<dependency>
  <groupId>org.apache.spark</groupId>
  <artifactId>spark-core_${scala.binary.version}</artifactId>
  <version>${spark.version}</version>
  <scope>provided</scope>
</dependency>
<dependency>
  <groupId>org.apache.spark</groupId>
  <artifactId>spark-sql_${scala.binary.version}</artifactId>
  <version>${spark.version}</version>
  <scope>provided</scope>
</dependency>
```

SBT 配置示例如下，占位符替换为集群实际版本。

```scala
scalaVersion := "<集群 Scala 版本>"
libraryDependencies += "org.apache.spark" %% "spark-core" % "<集群 Spark 版本>" % "provided"
libraryDependencies += "org.apache.spark" %% "spark-sql" % "<集群 Spark 版本>" % "provided"
```

提交打包后的 jar 时使用 `spark-submit --class <主类> <应用jar> [参数]`。应用依赖的其他 jar 通过 `--jars` 传入，配置文件或数据文件通过 `--files` 分发到各节点。

## 打包 Python 应用

Python 应用依赖多个源文件或第三方模块时，可以将依赖打包为 zip 文件，然后通过 `--py-files` 提交。以下命令将 `requirements.txt` 中的依赖安装到 `dependencies` 目录并打包。

```bash
pip install -t dependencies -r requirements.txt
cd dependencies
zip -r ../dependencies.zip .
```

提交应用时添加 `--py-files` 参数。

```bash
spark-submit --master yarn --deploy-mode client --py-files dependencies.zip,other-libs.zip main.py --job jobname
```

纯 Python 模块可以从 zip 包中导入。包含 C 扩展的模块无法从 zip 包导入，需要在集群各节点安装对应的依赖。

## 相关页面

- [Spark概述](/uhadoop/developer/spark/overview)介绍组件架构、运行方式和集成。
- [Spark 基础使用](/uhadoop/developer/spark/basic)介绍作业提交、交互式环境和日志查看。
- [Spark 高阶使用](/uhadoop/developer/spark/advanced)介绍 HistoryServer、配置项和 ThriftServer。
- [Spark 最佳实践](/uhadoop/developer/spark/best-practices)介绍资源规划、日志清理和排查要点。
- [Spark 常见问题](/uhadoop/developer/spark/faq)汇总常见问题。
- [Hive概述](/uhadoop/developer/hive/overview)和[Hive 基础使用](/uhadoop/developer/hive/basic)介绍 Hive 使用方式。
- [Spark FAQ](/uhadoop/user/spark)提供用户侧问题汇总。
