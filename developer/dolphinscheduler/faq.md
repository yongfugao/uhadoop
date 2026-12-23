# DolphinScheduler 常见问题

本文列出 DolphinScheduler 的常见故障和处理方法。更多用户侧问题见[集群使用](/uhadoop/user/general)和[故障排查](/uhadoop/user/troubleshooting)。

## Web UI 无法访问

先确认 master1 的 12345 端口已开放，访问端可以通过 EIP 或防火墙访问该端口。访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

如果网络已通但页面仍无法打开，在 master1 上检查 `service dolphinscheduler-apiserver status` 和 API Server 日志。端口监听异常时执行 `service dolphinscheduler-apiserver restart`。

## 服务无法启动

查看 `/var/log/dolphinscheduler` 中对应角色的日志，根据错误信息检查配置文件。常见检查项如下。

- 检查 `conf/dolphinscheduler_env.sh` 中的 `JAVA_HOME`、`HADOOP_HOME` 等路径是否存在。
- 检查 `conf/common.properties` 中的 ZooKeeper 和数据目录配置。
- 检查元数据库连接配置，确认数据库可访问。
- 检查 `api-server/conf/application.yaml` 中的端口和上下文路径。

## Worker 未注册

在 ZooKeeper 中检查 `/dolphinscheduler/nodes/worker` 路径。路径下没有 Core 节点时，登录 Core 节点检查 Worker 进程状态和日志。

```bash
sh /home/dolphinscheduler/dolphinscheduler/bin/dolphinscheduler-daemon.sh status worker-server
```

确认 Core 节点可以访问 ZooKeeper，并检查 Worker 配置和日志中的报错。如果 Worker 进程不存在，使用 `dolphinscheduler-daemon.sh start worker-server` 启动。

## 任务执行失败

先在 Web UI 中打开失败的任务实例，查看任务日志和错误信息。再检查以下项目。

- 确认任务执行用户或租户具有读取作业文件、资源文件和 Hadoop 配置文件的权限。
- 确认任务执行用户具有目标 HDFS 目录或数据库的读写权限。
- 检查 Spark、Hive 等任务依赖的集群服务状态。YARN 应用可以在[YARN概述](/uhadoop/developer/yarn/overview)中查看，HDFS 状态见[HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)。
- 检查 Worker 日志中是否有资源不足或任务启动失败的错误。

DataX 作业失败时，检查 Shell 命令是否在 `/home/hadoop/conf` 目录执行，以及作业 JSON 和目标目录权限。排查方法见[DataX 基础使用](/uhadoop/developer/datax/basic)和[DataX 常见问题](/uhadoop/developer/datax/faq)。

## 相关页面

- 服务角色、部署拓扑和登录方式见[DolphinScheduler概述](/uhadoop/developer/dolphinscheduler/overview)。
- 工作流创建和任务配置见[DolphinScheduler 快速开始](/uhadoop/developer/dolphinscheduler/quick-start)。
- Shell 任务示例见[DolphinScheduler 集成示例](/uhadoop/developer/dolphinscheduler/integration-example)，服务管理和日志见[DolphinScheduler 配置指引](/uhadoop/developer/dolphinscheduler/configuration-guide)。
- 使用建议见[DolphinScheduler 最佳实践](/uhadoop/developer/dolphinscheduler/best-practices)。
- Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)，集群服务管理见[服务管理](/uhadoop/guide/service/index)。
- 集群使用说明见[集群使用](/uhadoop/user/general)，故障排查见[故障排查](/uhadoop/user/troubleshooting)。
