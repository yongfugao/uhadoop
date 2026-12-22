# DolphinScheduler 基础使用

本文介绍通过 DolphinScheduler Web UI 登录、创建项目和工作流、运行工作流、查看日志，以及使用资源中心和数据源中心。界面语言可能随浏览器或用户设置变化。

## 登录并创建项目

访问 `http://<master1>:12345/dolphinscheduler/ui/`，其中 `<master1>` 为 master1 节点地址。Web UI 接入方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

使用管理员账号 `admin` 登录，初始密码与集群密码相同，以实际部署为准。进入项目管理页面，创建项目。工作流在项目下创建和管理。

## 创建工作流

进入工作流定义，创建新的工作流，然后从任务类型列表拖拽任务节点到画布。多个任务节点之间通过连线设置执行依赖。

常用任务类型和配置要点如下。

| 任务类型 | 配置要点 |
| --- | --- |
| Shell | 执行 Shell 命令或脚本。可以使用集群上的命令行工具调用 DataX 或其他程序。 |
| SQL | 通过数据源中心中的数据库连接执行 SQL。 |
| Hive | 提交 Hive SQL。可以使用 HiveServer2 连接或数据源中心中的数据源，连接方式见[Hive 基础使用](/uhadoop/developer/hive/basic)。 |
| Spark | 使用 `conf/dolphinscheduler_env.sh` 中配置的 `SPARK_HOME1` 和 `SPARK_HOME2`。当前集群两者均指向 `/home/hadoop/spark`。 |
| DataX | 需要配置 `DATAX_LAUNCHER` 和 `PYTHON_LAUNCHER` 环境变量。当前集群默认未配置这两个变量，建议使用 Shell 任务调用 DataX，方法见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)。 |
| Python | 执行 Python 任务。`conf/dolphinscheduler_env.sh` 中的 `PYTHON_HOME` 为 `/usr/bin/python`。 |

任务依赖通过节点连线设置。定时调度在工作流定义中配置。配置完成后上线工作流，上线后的工作流会按调度配置运行，也可以手动运行。

Shell 任务调用 DataX 和 Spark 作业的示例见[DolphinScheduler 高阶使用](/uhadoop/developer/dolphinscheduler/advanced)。

## 运行工作流并查看日志

工作流上线后，手动运行会生成工作流实例。在工作流实例页面查看运行状态。每个任务节点会生成对应的任务实例，打开任务实例可以查看执行日志和失败信息。

任务由 Core 节点上的 Worker 执行。Worker 向 ZooKeeper 注册，注册路径为 `/dolphinscheduler/nodes/worker`。如果任务一直处于等待状态，先检查 Worker 是否正常注册，排查方法见[DolphinScheduler 高阶使用](/uhadoop/developer/dolphinscheduler/advanced)和[DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)。

## 使用资源中心和数据源中心

资源中心用于管理任务使用的文件。上传的文件存储在 HDFS 的 `/dolphinscheduler` 目录下，对应 `common.properties` 中的 `resource.storage.upload.base.path`。在任务中引用资源前确认执行用户具有读取权限。

数据源中心用于维护 SQL 和 Hive 任务使用的数据库连接。创建 SQL 或 Hive 任务前，先在数据源中心创建对应的数据源。HiveServer2 的连接方式见[Hive 基础使用](/uhadoop/developer/hive/basic)。

## 相关页面

- 服务角色、安装路径、配置和登录方式见[DolphinScheduler概述](/uhadoop/developer/dolphinscheduler/overview)。
- Shell 任务示例、服务管理和日志见[DolphinScheduler 高阶使用](/uhadoop/developer/dolphinscheduler/advanced)。
- 使用建议见[DolphinScheduler 最佳实践](/uhadoop/developer/dolphinscheduler/best-practices)。
- 排查问题见[DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)。
- DataX 作业配置见[DataX 基础使用](/uhadoop/developer/datax/basic)，调度集成见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)。
- Spark 作业说明见[Spark概述](/uhadoop/developer/spark/overview)，Hive 连接见[Hive 基础使用](/uhadoop/developer/hive/basic)。
- Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。
