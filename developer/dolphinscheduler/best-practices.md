# DolphinScheduler 最佳实践

本文总结 DolphinScheduler 在工作流设计、任务命令、权限、调度告警和备份方面的建议。具体操作见[DolphinScheduler 快速开始](/uhadoop/developer/dolphinscheduler/quick-start)、[DolphinScheduler 集成示例](/uhadoop/developer/dolphinscheduler/integration-example)和[DolphinScheduler 配置指引](/uhadoop/developer/dolphinscheduler/configuration-guide)。

## 工作流设计

将复杂流程拆分为多个任务节点，通过连线设置执行依赖，便于定位失败节点和查看任务日志。创建任务前确认集群已安装任务依赖的服务。Hive 任务连接 HiveServer2，Spark 任务使用 `dolphinscheduler_env.sh` 中的 `SPARK_HOME1` 和 `SPARK_HOME2`。配置完成后先上线并手动运行一次，验证任务命令和依赖路径。

DolphinScheduler 默认未配置 DataX 任务类型需要的 `DATAX_LAUNCHER` 和 `PYTHON_LAUNCHER`，调用 DataX 时直接使用 Shell 任务。需要 DataX 任务类型时，按[DataX 最佳实践](/uhadoop/developer/datax/best-practices)配置环境变量。

## 任务路径与权限

- DataX 和 Spark 命令使用绝对路径。DataX 脚本为 `/home/hadoop/datax/bin/datax.py`，Spark 提交命令为 `/home/hadoop/spark/bin/spark-submit`。
- 涉及 HDFS 的 DataX 作业在命令中先执行 `cd /home/hadoop/conf`，让 DataX 读取 Hadoop 配置并解析 `hdfs://Ucluster`。
- 任务由 Core 节点上的 Worker 执行。确认 Worker 节点可以读取作业 JSON、资源文件、应用文件和依赖。
- 确认任务执行用户或租户具有读取作业文件、资源文件和 Hadoop 配置文件的权限，并具有目标 HDFS 目录或数据库的读写权限。
- 资源中心上传的文件存储在 HDFS 的 `/dolphinscheduler` 目录，引用前检查执行用户权限。

## 调度与失败告警

定时调度在工作流定义中配置。上线后的工作流按调度配置运行，也可以手动运行。为关键工作流配置失败告警，Alert Server 端口为 50052，部署节点以实际集群为准。

任务失败时，先在 Web UI 中打开任务实例查看日志，再按[DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)检查执行用户权限、依赖服务和 Worker 日志。

## 备份与运维

升级、迁移或清理数据前，备份 master1 上的 MySQL 数据库 `dolphinscheduler`，并控制备份文件的访问权限。修改配置后重启对应角色。重启可能中断正在运行的工作流实例，安排在低峰期操作。

`dolphinscheduler_env.sh` 包含数据库连接信息，不要将账号密码写入文档或提交到代码仓库。

## 相关页面

- 服务角色、部署拓扑和登录方式见[DolphinScheduler概述](/uhadoop/developer/dolphinscheduler/overview)。
- 工作流创建和任务配置见[DolphinScheduler 快速开始](/uhadoop/developer/dolphinscheduler/quick-start)。
- Shell 任务示例见[DolphinScheduler 集成示例](/uhadoop/developer/dolphinscheduler/integration-example)，服务管理和日志见[DolphinScheduler 配置指引](/uhadoop/developer/dolphinscheduler/configuration-guide)。
- 常见问题见[DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)。
- DataX 调度集成见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)，Airflow 编排见[Airflow概述](/uhadoop/developer/airflow/overview)。
- HDFS 命令见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)，YARN 查看见[YARN概述](/uhadoop/developer/yarn/overview)。
- 控制台服务管理见[服务管理](/uhadoop/guide/service/index)。
