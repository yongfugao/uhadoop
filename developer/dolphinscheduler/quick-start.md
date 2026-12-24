# DolphinScheduler 快速开始

本文介绍登录 DolphinScheduler Web UI、创建项目和运行工作流的基本流程。界面语言可能随浏览器或用户设置变化。

## 登录

访问 `http://<master1>:12345/dolphinscheduler/ui/`，其中 `<master1>` 为 master1 节点地址。Web UI 接入方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

管理员账号为 `admin`，初始密码为集群密码，以实际部署为准，首次登录后建议修改密码。

## 创建项目和工作流

进入项目管理页面创建项目，工作流在项目下创建和管理。进入工作流定义后创建新的工作流，从任务类型列表拖拽任务节点到画布，并通过连线设置任务依赖。

常用任务类型和配置要点如下。

| 任务类型 | 配置要点 |
| --- | --- |
| Shell | 执行 Shell 命令或脚本，可以调用 DataX 或其他程序。 |
| SQL | 通过数据源中心中的数据库连接执行 SQL。 |
| Hive | 提交 Hive SQL，可以使用 HiveServer2 连接或数据源中心中的数据源，连接方式见[Hive 基础使用](/uhadoop/developer/hive/basic)。 |
| Spark | 使用 `conf/dolphinscheduler_env.sh` 中配置的 `SPARK_HOME1` 和 `SPARK_HOME2`，当前集群均指向 `/home/hadoop/spark`。 |
| DataX | 需要配置 `DATAX_LAUNCHER` 和 `PYTHON_LAUNCHER` 环境变量。当前集群默认未配置这两个变量，建议使用 Shell 任务调用 DataX。 |
| Python | 执行 Python 任务，`conf/dolphinscheduler_env.sh` 中的 `PYTHON_HOME` 为 `/usr/bin/python`。 |

配置完成后上线工作流。上线后的工作流会按调度配置运行，也可以手动运行。

## 运行工作流并查看日志

工作流上线后，手动运行会生成工作流实例。在工作流实例页面查看运行状态，任务节点会生成对应的任务实例，打开任务实例可以查看执行日志和失败信息。

任务由 Core 节点上的 Worker 执行，Worker 向 ZooKeeper 注册，注册路径为 `/dolphinscheduler/nodes/worker`。如果任务一直处于等待状态，按[DolphinScheduler 配置指引](/uhadoop/developer/dolphinscheduler/configuration-guide)和[DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)检查 Worker 状态。

## 资源中心和数据源中心

资源中心用于管理任务使用的文件，上传的文件存储在 HDFS 的 `/dolphinscheduler` 目录。在任务中引用资源前确认执行用户具有读取权限。

数据源中心用于维护 SQL 和 Hive 任务使用的数据库连接。创建 SQL 或 Hive 任务前，先在数据源中心创建对应的数据源。

创建 Hive 数据源时，主机填写 master2 节点地址，端口填写 HiveServer2 的 `10000`，数据库填写 `default`，用户名填写 `hadoop`，密码为空。连接地址和参数说明见[Hive 基础使用](/uhadoop/developer/hive/basic)。创建 MySQL 等其他数据源时，填写目标数据库的连接地址、端口、用户名和密码，并确认 Worker 所在的 Core 节点可以访问目标数据库。

## 相关页面

- [DolphinScheduler概述](/uhadoop/developer/dolphinscheduler/overview)介绍部署拓扑和访问方式。
- [DolphinScheduler 集成示例](/uhadoop/developer/dolphinscheduler/integration-example)介绍 Shell 任务调用 DataX 和 Spark 作业。
- [DolphinScheduler 配置指引](/uhadoop/developer/dolphinscheduler/configuration-guide)介绍安装路径、配置文件和运维配置。
- [DolphinScheduler 最佳实践](/uhadoop/developer/dolphinscheduler/best-practices)介绍工作流设计和权限建议。
- [DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)汇总常见故障处理。
