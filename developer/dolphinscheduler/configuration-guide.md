# DolphinScheduler 配置指引

本文介绍 DolphinScheduler 3.1.9 的安装路径、配置文件、服务管理、日志和注册信息。文中 `uhadoop-******-master1` 表示 master1 节点的主机名，`******` 为实际集群标识。

## 安装路径与配置

DolphinScheduler 安装在 `/home/dolphinscheduler/dolphinscheduler`，该路径是版本目录的软链接，进程用户为 `dolphinscheduler`。数据目录为 `/data/dolphinscheduler`，日志目录为 `/var/log/dolphinscheduler`，该路径软链接到 `/data/.log/dolphinscheduler`。

配置文件位于安装目录下的 `conf/` 和各角色目录中，包括 `conf/common.properties`、`conf/dolphinscheduler_env.sh`、`api-server/conf/application.yaml` 以及各角色目录下的 `conf/`。

`common.properties` 中的常用配置如下。

- 资源存储类型为 HDFS，`resource.storage.upload.base.path=/dolphinscheduler`。
- `resource.hdfs.fs.defaultFS=hdfs://Ucluster`。
- `data.basedir.path=/data/dolphinscheduler`。

`dolphinscheduler_env.sh` 中设置了 `JAVA_HOME`、Hadoop、Spark、Hive、Flink 和 Python 等环境路径。该文件包含数据库连接信息，查看和修改时注意文件权限，不要将账号密码写入文档或提交到代码仓库。

## 服务管理

API Server 和 Master Server 在 master1 上通过系统服务脚本管理。

```bash
service dolphinscheduler-apiserver status
service dolphinscheduler-apiserver start
service dolphinscheduler-apiserver restart
service dolphinscheduler-masterserver status
service dolphinscheduler-masterserver start
service dolphinscheduler-masterserver restart
```

服务脚本封装了安装目录下的 `dolphinscheduler-daemon.sh`。`bin/` 目录还包含 `start-all.sh`、`stop-all.sh` 和 `status-all.sh`。

Worker 部署在 Core 节点，Alert Server 的部署节点以实际为准。使用 `dolphinscheduler-daemon.sh` 启停这两个角色。以 Worker 为例，在 Core 节点执行以下命令。

```bash
sh /home/dolphinscheduler/dolphinscheduler/bin/dolphinscheduler-daemon.sh status worker-server
sh /home/dolphinscheduler/dolphinscheduler/bin/dolphinscheduler-daemon.sh stop worker-server
sh /home/dolphinscheduler/dolphinscheduler/bin/dolphinscheduler-daemon.sh start worker-server
```

Alert Server 的命令如下。

```bash
sh /home/dolphinscheduler/dolphinscheduler/bin/dolphinscheduler-daemon.sh stop alert-server
sh /home/dolphinscheduler/dolphinscheduler/bin/dolphinscheduler-daemon.sh start alert-server
```

重启服务可能中断正在运行的工作流实例。执行重启前确认业务影响，安排在低峰期操作。控制台[服务管理](/uhadoop/guide/service/index)页面提供集群服务管理入口。

## 日志与健康检查

API Server、Master Server、Worker 和 Alert Server 的日志写入 `/var/log/dolphinscheduler`。服务启动失败、任务调度异常或任务执行失败时，查看对应角色的日志。任务级别的日志也可以在 Web UI 的任务实例中查看。

在 master1 节点执行以下命令检查 API Server 状态。

```bash
curl http://<master1>:12345/dolphinscheduler/actuator/health
```

返回结果包含 `"status":"UP"` 表示 API Server 正常。如果命令无法连接，检查 API Server 服务状态和 master1 的 12345 端口监听情况。

Master Server 和 Worker 在 ZooKeeper 中注册。Master Server 的注册路径为 `/dolphinscheduler/nodes/master`，Worker 的注册路径为 `/dolphinscheduler/nodes/worker`，Worker 使用 1234 端口。Worker 列表为空或缺少 Core 节点时，检查 Core 节点上的 Worker 服务状态、Worker 日志和 ZooKeeper 连通性。

资源中心上传的文件存储在 HDFS 的 `/dolphinscheduler` 目录，可以执行 `hadoop fs -ls /dolphinscheduler` 检查资源文件。

## 备份元数据

DolphinScheduler 的元数据保存在 master1 的 MySQL 数据库 `dolphinscheduler` 中，包含工作流定义、调度配置和实例记录。升级、迁移或清理数据前先备份该数据库。备份前评估对数据库的影响，并控制备份文件的访问权限。

## 相关页面

- [DolphinScheduler概述](/uhadoop/developer/dolphinscheduler/overview)介绍部署拓扑和访问方式。
- [DolphinScheduler 快速开始](/uhadoop/developer/dolphinscheduler/quick-start)介绍项目、工作流和任务配置。
- [DolphinScheduler 集成示例](/uhadoop/developer/dolphinscheduler/integration-example)介绍 Shell 任务调用 DataX 和 Spark 作业。
- [DolphinScheduler 最佳实践](/uhadoop/developer/dolphinscheduler/best-practices)介绍工作流设计和权限建议。
- [DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)汇总常见故障处理。
- [服务管理](/uhadoop/guide/service/index)提供控制台服务管理入口。
