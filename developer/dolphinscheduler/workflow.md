# DolphinScheduler 工作流与任务

本文介绍通过 DolphinScheduler Web UI 创建和运行工作流，并给出调用 DataX 和 Spark 的示例。界面语言可能随浏览器或用户设置变化。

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
| Hive | 提交 Hive SQL。可以使用 HiveServer2 连接或数据源中心中的数据源，连接方式见[Hive 连接](/uhadoop/developer/hive/connect)。 |
| Spark | 使用 `conf/dolphinscheduler_env.sh` 中配置的 `SPARK_HOME1` 和 `SPARK_HOME2`。当前集群两者均指向 `/home/hadoop/spark`。 |
| DataX | 需要配置 `DATAX_LAUNCHER` 和 `PYTHON_LAUNCHER` 环境变量。当前集群默认未配置这两个变量，建议使用 Shell 任务调用 DataX。 |
| Python | 执行 Python 任务。`conf/dolphinscheduler_env.sh` 中的 `PYTHON_HOME` 为 `/usr/bin/python`。 |

任务依赖通过节点连线设置。定时调度在工作流定义中配置。配置完成后上线工作流，上线后的工作流会按调度配置运行，也可以手动运行。

## Shell 任务调用 DataX

在 Shell 任务的脚本中写入以下命令。

```bash
cd /home/hadoop/conf && python /home/hadoop/datax/bin/datax.py /path/to/job.json
```

将 `/path/to/job.json` 替换为 DataX 作业文件的实际路径。进入 `/home/hadoop/conf` 后，Hadoop 配置文件位于 DataX 的 classpath 中，DataX 可以解析 `hdfs://Ucluster`。任务执行用户需要能读取作业 JSON 和 Hadoop 配置文件。

DataX 作业的编写方法见[DataX 作业配置与执行](/uhadoop/developer/datax/job)，与调度的集成方式见[DataX 与调度集成](/uhadoop/developer/datax/integration)。

## Shell 任务提交 Spark 作业

也可以使用 Shell 任务直接提交 Spark 作业。示例命令以提交 Python 应用为例。

```bash
/home/hadoop/spark/bin/spark-submit --master yarn --deploy-mode client /path/to/app.py
```

提交前确认应用文件和依赖在 Worker 节点可访问，并检查 YARN 资源是否充足。Spark 作业的运行状态可以在 YARN 中查看，见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)。

## 运行工作流并查看日志

工作流上线后，手动运行会生成工作流实例。在工作流实例页面查看运行状态。每个任务节点会生成对应的任务实例，打开任务实例可以查看执行日志和失败信息。

任务由 Core 节点上的 Worker 执行。Worker 向 ZooKeeper 注册，注册路径为 `/dolphinscheduler/nodes/worker`。如果任务一直处于等待状态，先检查 Worker 是否正常注册，排查方法见[DolphinScheduler 运维管理](/uhadoop/developer/dolphinscheduler/operations)。

## 使用资源中心和数据源中心

资源中心用于管理任务使用的文件。上传的文件存储在 HDFS 的 `/dolphinscheduler` 目录下，对应 `common.properties` 中的 `resource.storage.upload.base.path`。在任务中引用资源前确认执行用户具有读取权限。

数据源中心用于维护 SQL 和 Hive 任务使用的数据库连接。创建 SQL 或 Hive 任务前，先在数据源中心创建对应的数据源。HiveServer2 的连接方式见[Hive 连接](/uhadoop/developer/hive/connect)。

## 相关页面

以下页面提供 DolphinScheduler 的概览、配置和运维说明。

- 服务角色、安装路径和登录方式见[DolphinScheduler 服务概览](/uhadoop/developer/dolphinscheduler/overview)。
- 服务启停、配置文件和故障处理见[DolphinScheduler 运维管理](/uhadoop/developer/dolphinscheduler/operations)。
- DataX 作业配置见[DataX 作业配置与执行](/uhadoop/developer/datax/job)。
- Spark 作业说明见[Spark 作业提交](/uhadoop/developer/spark/jobs)，Hive 连接说明见[Hive 连接](/uhadoop/developer/hive/connect)。
- 常见问题见[集群使用](/uhadoop/user/general)和[故障排查](/uhadoop/user/troubleshooting)。
