# DolphinScheduler 高阶使用

本文介绍 Shell 任务调用 DataX 和 Spark 作业的示例，以及服务管理、日志、配置、健康检查、ZooKeeper 注册、资源目录和备份操作。文中 `uhadoop-******-master1` 表示 master1 节点的主机名，`******` 为实际集群标识。

## Shell 任务调用 DataX

在 Shell 任务的脚本中写入以下命令。

```bash
cd /home/hadoop/conf && python /home/hadoop/datax/bin/datax.py /path/to/job.json
```

将 `/path/to/job.json` 替换为 DataX 作业文件的实际路径。进入 `/home/hadoop/conf` 后，Hadoop 配置文件位于 DataX 的 classpath 中，DataX 可以解析 `hdfs://Ucluster`。任务执行用户需要能读取作业 JSON 和 Hadoop 配置文件。

DataX 作业配置见[DataX 基础使用](/uhadoop/developer/datax/basic)，写入 HDFS 和运行参数见[DataX 高阶使用](/uhadoop/developer/datax/advanced)，调度集成见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)。

## Shell 任务提交 Spark 作业

也可以使用 Shell 任务直接提交 Spark 作业。以下示例提交 Python 应用。

```bash
/home/hadoop/spark/bin/spark-submit --master yarn --deploy-mode client /path/to/app.py
```

提交前确认应用文件和依赖在 Worker 节点可访问，并检查 YARN 资源是否充足。Spark 作业的运行状态可以在 YARN 中查看，见[YARN概述](/uhadoop/developer/yarn/overview)。Spark 作业说明见[Spark概述](/uhadoop/developer/spark/overview)和[Spark 基础使用](/uhadoop/developer/spark/basic)。

## 服务管理

API Server 和 Master Server 在 master1 上通过系统服务脚本管理。在 master1 节点执行以下命令查看状态、启动或重启服务。

```bash
service dolphinscheduler-apiserver status
service dolphinscheduler-apiserver start
service dolphinscheduler-apiserver restart
service dolphinscheduler-masterserver status
service dolphinscheduler-masterserver start
service dolphinscheduler-masterserver restart
```

服务脚本封装了安装目录下的 `dolphinscheduler-daemon.sh`。`bin/` 目录还包含 `start-all.sh`、`stop-all.sh` 和 `status-all.sh`。

Worker 部署在 Core 节点，Alert Server 的部署节点以实际集群为准。使用 `dolphinscheduler-daemon.sh` 启停这两个角色。以 Worker 为例，在 Core 节点执行以下命令。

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

重启服务可能中断正在运行的工作流实例。执行重启前确认业务影响，安排在低峰期操作。控制台[服务管理](/uhadoop/guide/service/index)页面提供集群服务管理入口，页面中可用的操作以控制台显示为准。

## 查看日志与修改配置

日志目录为 `/var/log/dolphinscheduler`，该路径软链接到 `/data/.log/dolphinscheduler`。API Server、Master Server、Worker 和 Alert Server 的日志写入该目录。服务启动失败、任务调度异常或任务执行失败时，查看对应角色的日志。任务级别的日志也可以在 Web UI 的任务实例中查看。

配置文件位于安装目录 `/home/dolphinscheduler/dolphinscheduler` 下的 `conf/` 和各角色目录中，包括 `conf/common.properties`、`conf/dolphinscheduler_env.sh`、`api-server/conf/application.yaml` 以及各角色目录下的 `conf/`。`common.properties` 中 `resource.storage.upload.base.path=/dolphinscheduler`，`data.basedir.path=/data/dolphinscheduler`；`dolphinscheduler_env.sh` 设置 `JAVA_HOME`、Hadoop、Spark、Hive 和 Python 等环境路径。数据目录为 `/data/dolphinscheduler`。

修改配置文件后，重启对应角色的服务使配置生效。修改 `dolphinscheduler_env.sh` 后需要重启使用该环境的服务。`dolphinscheduler_env.sh` 包含数据库连接信息，查看和修改时注意文件权限，不要将账号密码写入文档或提交到代码仓库。

## 健康检查、注册检查和资源目录

在 master1 节点执行以下命令检查 API Server 状态。

```bash
curl http://<master1>:12345/dolphinscheduler/actuator/health
```

返回结果包含 `"status":"UP"` 表示 API Server 正常。如果命令无法连接，检查 API Server 服务状态和 master1 的 12345 端口监听情况。

Master Server 和 Worker 在 ZooKeeper 中注册。注册路径如下。

- Master Server 的注册路径为 `/dolphinscheduler/nodes/master`。
- Worker 的注册路径为 `/dolphinscheduler/nodes/worker`，Worker 使用 1234 端口。

使用 ZooKeeper 客户端查看上述路径下的节点。Worker 列表为空或缺少 Core 节点时，检查 Core 节点上的 Worker 服务状态、Worker 日志和 ZooKeeper 连通性。

资源中心上传的文件存储在 HDFS 的 `/dolphinscheduler` 目录。检查资源文件或空间占用时，执行 `hadoop fs -ls /dolphinscheduler`，更多命令见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)。

## 备份元数据

DolphinScheduler 的元数据保存在 master1 的 MySQL 数据库 `dolphinscheduler` 中，包含工作流定义、调度配置和实例记录。升级、迁移或清理数据前先备份该数据库。备份前评估对数据库的影响，并控制备份文件的访问权限。

## 相关页面

- 服务角色、部署拓扑和登录方式见[DolphinScheduler概述](/uhadoop/developer/dolphinscheduler/overview)。
- 工作流创建和任务配置见[DolphinScheduler 基础使用](/uhadoop/developer/dolphinscheduler/basic)。
- 使用建议见[DolphinScheduler 最佳实践](/uhadoop/developer/dolphinscheduler/best-practices)。
- 常见问题见[DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)。
- DataX 作业配置见[DataX 基础使用](/uhadoop/developer/datax/basic)和[DataX 高阶使用](/uhadoop/developer/datax/advanced)。
- Spark 作业见[Spark 基础使用](/uhadoop/developer/spark/basic)，YARN 查看见[YARN概述](/uhadoop/developer/yarn/overview)，HDFS 操作见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)。
- 控制台服务管理见[服务管理](/uhadoop/guide/service/index)。
