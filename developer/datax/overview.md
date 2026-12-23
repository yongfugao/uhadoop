# DataX概述

DataX 是异构数据源离线同步工具，通过读取插件和写入插件在数据源之间同步数据。UHadoop 集群安装 DataX 202303，只提供命令行工具，没有常驻服务。

## 运行环境

- 版本：DataX 202303，运行时显示 `DataX (DATAX-OPENSOURCE-3.0)`。
- 安装路径：`/home/hadoop/datax`，主程序为 `/home/hadoop/datax/bin/datax.py`。
- 运行用户：`hadoop`。
- 运行环境：集群的 `python` 命令，版本为 Python 2.7.5。
- 核心配置：`/home/hadoop/datax/conf/core.json`，包含 JVM 参数 `-Xms1G -Xmx1G`。
- 插件目录：`plugin/reader/` 和 `plugin/writer/`，包含 `hdfsreader`、`hdfswriter`、`mysqlreader`、`mysqlwriter`、`streamreader`、`streamwriter` 等常用插件。
- 日志目录：`/home/hadoop/datax/log/<YYYY-MM-DD>/`。

DataX 的 classpath 为 `$DATAX_HOME/lib/*:.`。涉及 HDFS 的作业需要在 `/home/hadoop/conf` 目录执行，使 Hadoop 配置文件位于 classpath 中。

## 相关页面

- [DataX 基础使用](/uhadoop/developer/datax/basic)介绍作业 JSON 结构、验证示例和运行结果。
- [DataX 高阶使用](/uhadoop/developer/datax/advanced)介绍 HDFS 写入示例、MySQL 模板和运行参数。
- [DataX 最佳实践](/uhadoop/developer/datax/best-practices)介绍 Airflow 和 DolphinScheduler 调度集成。
- [DataX 常见问题](/uhadoop/developer/datax/faq)汇总常见错误处理方法。
- [Airflow概述](/uhadoop/developer/airflow/overview)和[DolphinScheduler概述](/uhadoop/developer/dolphinscheduler/overview)介绍调度系统。
- [HDFS 基础使用](/uhadoop/developer/hdfs/basic)和[YARN概述](/uhadoop/developer/yarn/overview)介绍相关组件。
