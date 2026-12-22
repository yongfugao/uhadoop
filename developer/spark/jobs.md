# Spark 作业提交

本文介绍在 UHadoop 集群使用 `spark-submit` 提交 Spark 作业、查看作业日志以及打包应用依赖。命令以 `hadoop` 用户在 Master 或 Client 节点执行。

## spark-submit 基本用法

Spark 安装目录为 `/home/hadoop/spark`。执行 `spark-submit --version` 可以查看 Spark 版本信息。`spark-submit` 的常用参数如下。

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

集群的 `spark-defaults.conf` 中配置了较大的默认资源，其中 `spark.driver.memory` 默认值为 `8g`，`spark.executor.memory` 默认值为 `4g`，`spark.executor.cores` 默认值为 `4`，`spark.driver.cores` 默认值为 `2`。提交作业时传入的参数会覆盖对应的默认值。小规格集群和测试任务需要降低 Driver 和 Executor 资源。完整默认配置见[Spark 运维与调优](/uhadoop/developer/spark/operations)。

## 提交 Pi 示例

以下命令以 client 模式提交 Spark 自带的 Python Pi 示例，资源设置为 1 个 Executor、1 核、1G 内存。

```bash
spark-submit --master yarn --deploy-mode client --num-executors 1 --executor-cores 1 --executor-memory 1G --driver-memory 1G /home/hadoop/spark/examples/src/main/python/pi.py 10
```

命令执行完成后，输出中包含 `Pi is roughly 3.141120` 一行，计算结果随随机采样略有差异。

Scala 和 Java 示例位于 `/home/hadoop/spark/examples/jars/spark-examples_2.12-3.5.3.jar`。以 cluster 模式提交 SparkPi 示例如下。

```bash
spark-submit --master yarn --deploy-mode cluster --class org.apache.spark.examples.SparkPi --num-executors 1 --executor-cores 1 --executor-memory 1G --driver-memory 1G /home/hadoop/spark/examples/jars/spark-examples_2.12-3.5.3.jar 10
```

示例程序使用的数据文件位于 `/home/hadoop/spark/examples/src/main/resources/`。cluster 模式的输出写入 YARN 日志，查看方法见下文。

## 选择部署模式

`--deploy-mode` 决定 Driver 的运行位置，可以根据作业场景选择。

- client 模式将 Driver 运行在提交作业的节点。作业输出直接打印到终端，适合调试和交互式任务。提交命令后客户端需要保持连接，直到作业结束。
- cluster 模式将 Driver 运行在 YARN ApplicationMaster 中。客户端提交作业后可以断开连接，适合生产作业。标准输出和错误信息写入 YARN 日志，需要到日志中查看。

Spark 3.5 使用 `--master yarn --deploy-mode client` 或 `--master yarn --deploy-mode cluster` 指定部署模式。旧文档中的 `--master yarn-client` 写法对应 `--master yarn --deploy-mode client`。

## 查看作业日志

YARN 应用列表、状态和日志的查看命令见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)。常用命令如下。

- 执行 `yarn application -list` 查看正在运行的作业。
- 执行 `yarn application -status <appId>` 查看指定作业的状态。
- 执行 `yarn logs -applicationId <appId>` 查看指定作业的日志。

YARN 日志聚合目录为 `hdfs://Ucluster/var/log/hadoop-yarn/apps/<user>/logs`，其中 `<user>` 为提交作业的用户名。Spark 的事件日志保存在 `hdfs://Ucluster/var/log/spark`。

Spark HistoryServer 部署在 master2 的 18080 端口，可以查看已结束作业的详情。Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)，也可以通过 `http://uhadoop-******-master2:18080/api/v1/applications` 获取应用列表。HistoryServer 的启停见[Spark 运维与调优](/uhadoop/developer/spark/operations)。

## 打包应用和依赖

### Java 和 Scala 应用

Java 和 Scala 应用使用 Maven 或 SBT 构建，依赖使用 Spark 3.5.3 和 Scala 2.12 坐标。集群已提供 Spark 依赖，打包时使用 `provided` 作用域。Maven 依赖示例如下。

```xml
<dependency>
  <groupId>org.apache.spark</groupId>
  <artifactId>spark-core_2.12</artifactId>
  <version>3.5.3</version>
  <scope>provided</scope>
</dependency>
<dependency>
  <groupId>org.apache.spark</groupId>
  <artifactId>spark-sql_2.12</artifactId>
  <version>3.5.3</version>
  <scope>provided</scope>
</dependency>
```

SBT 配置示例如下。

```scala
scalaVersion := "2.12.18"
libraryDependencies += "org.apache.spark" %% "spark-core" % "3.5.3" % "provided"
libraryDependencies += "org.apache.spark" %% "spark-sql" % "3.5.3" % "provided"
```

提交打包后的 jar 时使用 `spark-submit --class <主类> <应用jar> [参数]`。应用依赖的其他 jar 通过 `--jars` 传入，配置文件或数据文件通过 `--files` 分发到各节点。

### Python 应用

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

以下页面提供 Spark 的概览、交互式开发和运维说明。

- 组件架构、端口和配置路径见[Spark 服务概览](/uhadoop/developer/spark/overview)。
- 交互式环境、Spark SQL 和 Hive 访问见[Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)。
- HistoryServer、配置项和资源调优见[Spark 运维与调优](/uhadoop/developer/spark/operations)。
- YARN 应用查看见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)。
- HistoryServer Web UI 访问见[服务WebUI接入指南](/uhadoop/developer/webui)。
- 常见问题见 [Spark FAQ](/uhadoop/user/spark)。
