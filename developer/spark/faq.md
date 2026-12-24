# Spark 常见问题

本文汇总 Spark 的常见问题。更多用户侧问题见 [Spark FAQ](/uhadoop/user/spark) 和[集群使用](/uhadoop/user/general)。

## 如何使用 spark-sql 访问 Hive 表

如果 `spark-sql` 不能访问 Hive 表，依次检查以下操作是否在 UHadoop 集群和 Spark 客户端上完成。

- 将 `/home/hadoop/hive/conf/hive-site.xml` 和 `/home/hadoop/hbase/conf/hbase-site.xml` 复制到 `/home/hadoop/spark/conf/`。
- 将 `/home/hadoop/hive/lib/hive-serde-*.jar` 复制到 `/home/hadoop/spark/lib/`。
- 在 `/home/hadoop/spark/conf/spark-env.sh` 中增加以下配置。

```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/hadoop/lib/native
export SPARK_LIBRARY_PATH=$SPARK_LIBRARY_PATH:/home/hadoop/lib/native
export SPARK_CLASSPATH=$SPARK_CLASSPATH:/home/hadoop/share/hadoop/common/:/home/hadoop/share/hadoop/common/lib/:/home/hadoop/spark/lib/:/home/hadoop/hive/lib/:/home/hadoop/hbase/lib/*
```

集群的 Spark 配置目录默认包含 `hive-site.xml`，Spark 读取 Hive 元数据的常规说明见[Spark 开发指南](/uhadoop/developer/spark/develop)。

## 使用 Spark 连接数据库时提示 java.sql.SQLException

出现以下错误时，通常是数据库驱动版本不匹配。

```text
Exception in thread "main" java.sql.SQLException: No suitable driver found for jdbc:mysql://
```

集群提供的 MySQL 驱动位于 `/home/hadoop/hive/lib/mysql-connector-*.jar`。如果连接的数据库版本不匹配，下载与数据库版本匹配的 MySQL Connector/J 包替换旧驱动，或通过 `spark-submit` 的 `--jars` 参数传入新版本驱动 jar。其他数据库类似，使用对应的驱动包。

## 如何查看 Spark 运行任务的日志

少部分存量集群没有配置 Spark HistoryServer，看不到 Spark 任务的日志。可以按以下步骤配置。

修改所有集群节点和提交任务的客户端上的 `/home/hadoop/spark/conf/spark-defaults.conf`，增加以下配置。将 `******` 替换为实际集群标识。

```text
spark.history.ui.port 18080
spark.eventLog.dir hdfs://Ucluster/var/log/spark
spark.eventLog.enabled true
spark.yarn.historyServer.address uhadoop-******-master2:18080
spark.history.fs.logDirectory hdfs://Ucluster/var/log/spark
```

在所有 NodeManager 节点的 `/home/hadoop/conf/yarn-site.xml` 中增加以下配置，地址使用集群 master2 的主机名。修改后重启 NodeManager 服务。

```xml
<property>
  <name>yarn.log.server.url</name>
  <value>http://uhadoop-******-master2:19888/jobhistory/logs</value>
</property>
```

在所有 NodeManager 节点以 root 用户创建事件日志目录。

```bash
su -s /bin/bash hadoop -c 'hdfs dfs -mkdir hdfs://Ucluster/var/log/spark'
su -s /bin/bash hadoop -c 'hdfs dfs -chmod 777 hdfs://Ucluster/var/log/spark'
```

在 master2 节点以 `hadoop` 用户执行 `/home/hadoop/spark/sbin/start-history-server.sh` 启动 HistoryServer。

已配置 HistoryServer 的集群可以直接查看任务日志，访问方式和配置见[Spark 高阶使用](/uhadoop/developer/spark/advanced)。Hue 中 Livy 相关问题见[Hue 常见问题](/uhadoop/developer/hue/faq)。

## Spark 作业失败，如何查看日志

先通过提交命令输出、YARN Web UI 或 `yarn application -list -appStates ALL` 获取 Application ID，再执行以下命令查看 YARN 应用日志。

```bash
yarn logs -applicationId <appId>
```

常见问题按日志定位。

- 日志出现 `OutOfMemoryError` 或 `running beyond physical memory limits` 时，提高 Driver 或 Executor 内存，必要时通过 `spark.executor.memoryOverhead` 增加堆外内存，同时检查数据倾斜和单个任务处理的数据量。
- 日志出现 `No space left on device` 时，检查对应节点本地磁盘和 YARN 临时目录空间。
- Executor 频繁退出或任务长时间卡住时，检查 YARN 队列资源和节点状态，必要时降低并发或拆分作业。

作业结束后可以在 master2 的 18080 端口 HistoryServer 查看事件日志和 Stage 信息，访问方式见[Spark 高阶使用](/uhadoop/developer/spark/advanced)。

## 相关页面

- [Spark概述](/uhadoop/developer/spark/overview)介绍组件架构、运行方式和集成。
- [Spark 基础使用](/uhadoop/developer/spark/basic)介绍作业提交、交互式环境和日志查看。
- [Spark 开发指南](/uhadoop/developer/spark/develop)介绍 SparkSession、Hive 访问和应用打包。
- [Spark 高阶使用](/uhadoop/developer/spark/advanced)介绍 HistoryServer、配置项和 ThriftServer。
- [Spark 最佳实践](/uhadoop/developer/spark/best-practices)介绍资源规划、日志清理和排查要点。
- [Spark FAQ](/uhadoop/user/spark)和[集群使用](/uhadoop/user/general)提供用户侧问题汇总。
- [Hue 常见问题](/uhadoop/developer/hue/faq)介绍 Hue 相关报错处理。
