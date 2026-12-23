# DataX 常见问题

本文列出 DataX 运行中的常见错误和处理方法。更多用户侧问题见[集群使用](/uhadoop/user/general)和[故障排查](/uhadoop/user/troubleshooting)。

## 常见错误

| 现象 | 原因与处理 |
| --- | --- |
| `UnknownHostException: Ucluster` | 执行目录不在 `/home/hadoop/conf`，DataX 找不到 Hadoop 配置。先进入 `/home/hadoop/conf` 目录再执行，或将 Hadoop 配置文件加入 DataX classpath。 |
| `HdfsWriter-02` 提示目标路径不存在 | HDFS 写入前目标目录必须存在。执行 `hadoop fs -mkdir -p <目录>` 创建目录。 |
| Python 版本或启动错误 | DataX 使用集群的 `python` 命令运行。执行 `python --version` 检查版本，确认命令指向集群自带的 Python 解释器。 |
| 内存不足或 OOM | 调整 JVM 堆内存。`conf/core.json` 中的 JVM 参数为 `-Xms1G -Xmx1G`，可以使用 `-j/--jvm` 参数覆盖，或修改 `conf/core.json` 中的参数后重试。同时检查 `channel` 并发设置。 |
| `DBUtilErrorCode-03` 提示 `password` 不能为空 | `mysqlwriter` 等关系型数据库写入插件要求 `password` 必填。为数据库账号设置密码并填写到作业配置中，不要把密码写入文档或代码仓库。 |
| MySQL 连接失败或 `Communications link failure` | 检查 `jdbcUrl` 中的主机、端口、数据库名、账号密码和网络连通性，确认目标数据库允许执行节点访问。先用 `mysql` 客户端测试连接。 |
| HDFS 读取提示路径不存在或 `Permission denied` | 检查 `hdfsreader` 的 `defaultFS` 和 `path`，并确认执行用户对源文件有读取权限；执行 `hadoop fs -ls <path>` 验证。 |

## 排查入口

DataX 正常完成时，标准输出包含任务汇总和 `读写失败总数: 0`。命令退出码为 0 表示任务成功，非 0 表示任务失败。

DataX 日志写入执行节点上的 `/home/hadoop/datax/log/<YYYY-MM-DD>/` 目录。执行节点为 Airflow 的 master1，或 DolphinScheduler Worker 所在的 Core 节点。

作业配置和参数说明见[DataX 基础使用](/uhadoop/developer/datax/basic)和[DataX 高阶使用](/uhadoop/developer/datax/advanced)。调度任务失败时，先查看调度任务日志中的 DataX 汇总和错误信息，再检查 DataX 日志目录和 HDFS 目标目录。Airflow 日志见[Airflow 高阶使用](/uhadoop/developer/airflow/advanced)，DolphinScheduler 排查见[DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)。

HDFS 目录和权限问题见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)，YARN 作业见[YARN概述](/uhadoop/developer/yarn/overview)。

## 相关页面

- 版本、运行环境和插件见[DataX概述](/uhadoop/developer/datax/overview)。
- 作业结构、验证示例和结果查看见[DataX 基础使用](/uhadoop/developer/datax/basic)。
- HDFS 写入、MySQL 到 HDFS、HDFS 到 MySQL 和性能调优见[DataX 高阶使用](/uhadoop/developer/datax/advanced)。
- Airflow 和 DolphinScheduler 调度 DataX 的方法见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)。
- Airflow 服务运维见[Airflow 高阶使用](/uhadoop/developer/airflow/advanced)，DolphinScheduler 排查见[DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)。
- HDFS 命令见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)，YARN 查看见[YARN概述](/uhadoop/developer/yarn/overview)。
- 集群使用说明见[集群使用](/uhadoop/user/general)，故障排查见[故障排查](/uhadoop/user/troubleshooting)。
