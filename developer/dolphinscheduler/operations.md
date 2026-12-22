# DolphinScheduler 运维管理

本文介绍 DolphinScheduler 的服务管理、日志查看、配置修改、健康检查、ZooKeeper 注册检查和常见故障处理。文中 `uhadoop-******-master1` 表示 master1 节点的主机名，`******` 为实际集群标识。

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

## 查看日志

DolphinScheduler 的日志目录为 `/var/log/dolphinscheduler`，该路径软链接到 `/data/.log/dolphinscheduler`。API Server、Master Server、Worker 和 Alert Server 的日志写入该目录。

服务启动失败、任务调度异常或任务执行失败时，查看对应角色的日志。任务级别的日志也可以在 Web UI 的任务实例中查看。

## 修改配置文件

配置文件位于 `/home/dolphinscheduler/dolphinscheduler` 下的 `conf/` 和各角色目录中。主要文件和用途如下。

| 文件 | 说明 |
| --- | --- |
| `conf/common.properties` | HDFS 资源存储、ZooKeeper 注册、数据目录等公共配置 |
| `conf/dolphinscheduler_env.sh` | `JAVA_HOME`、数据库连接、Hadoop、Spark、Hive、Flink 和 Python 环境 |
| `api-server/conf/application.yaml` | API Server 端口 `12345` 和上下文路径 `/dolphinscheduler/` |
| 各角色目录下的 `conf/` | Master、Worker、Alert Server 的服务配置 |

`common.properties` 中的常用配置包括以下内容。

- `resource.storage.upload.base.path=/dolphinscheduler`，资源文件写入 HDFS 的 `/dolphinscheduler` 目录。
- `resource.hdfs.fs.defaultFS=hdfs://Ucluster`。
- `data.basedir.path=/data/dolphinscheduler`。
- ZooKeeper 注册配置，节点路径为 `/dolphinscheduler/nodes/master` 和 `/dolphinscheduler/nodes/worker`。

`dolphinscheduler_env.sh` 中的常用环境变量包括以下内容。

- `JAVA_HOME=/usr/java/latest`。
- `DATABASE=mysql`，数据源地址指向 master1 的 3306 端口和数据库 `dolphinscheduler`。
- `HADOOP_HOME=/home/hadoop`，`HADOOP_CONF_DIR=/home/hadoop/etc/hadoop`。
- `SPARK_HOME1=/home/hadoop/spark`，`SPARK_HOME2=/home/hadoop/spark`。
- `HIVE_HOME=/home/hadoop/hive`，`FLINK_HOME=/home/hadoop/flink`。
- `PYTHON_HOME=/usr/bin/python`。

修改配置文件后，重启对应角色的服务使配置生效。修改 `dolphinscheduler_env.sh` 后需要重启使用该环境的服务。`dolphinscheduler_env.sh` 包含数据库连接信息，查看和修改时注意文件权限，不要将账号密码写入文档或提交到代码仓库。

## 健康检查

在 master1 节点执行以下命令检查 API Server 状态。

```bash
curl http://<master1>:12345/dolphinscheduler/actuator/health
```

返回结果包含 `"status":"UP"` 表示 API Server 正常。如果命令无法连接，检查 API Server 服务状态和 master1 的 12345 端口监听情况。

## 检查 ZooKeeper 注册与 HDFS 资源目录

Master Server 和 Worker 在 ZooKeeper 中注册。注册路径如下。

- Master Server 的注册路径为 `/dolphinscheduler/nodes/master`。
- Worker 的注册路径为 `/dolphinscheduler/nodes/worker`，Worker 使用 1234 端口。

使用 ZooKeeper 客户端查看上述路径下的节点。Worker 列表为空或缺少 Core 节点时，检查 Core 节点上的 Worker 服务状态、Worker 日志和 ZooKeeper 连通性。

资源中心上传的文件存储在 HDFS 的 `/dolphinscheduler` 目录。检查资源文件或空间占用时，可以执行 `hadoop fs -ls /dolphinscheduler`，更多命令见[HDFS 命令参考](/uhadoop/developer/hdfs/commands)。

## 备份元数据

DolphinScheduler 的元数据保存在 master1 的 MySQL 数据库 `dolphinscheduler` 中，包含工作流定义、调度配置和实例记录。升级、迁移或清理数据前先备份该数据库。备份前评估对数据库的影响，并控制备份文件的访问权限。

## 常见故障处理

### Web UI 无法访问

先确认 master1 的 12345 端口已开放，访问端可以通过 EIP 或防火墙访问该端口。访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

如果网络已通但页面仍无法打开，在 master1 上检查 `service dolphinscheduler-apiserver status` 和 API Server 日志。端口监听异常时执行 `service dolphinscheduler-apiserver restart`。

### 服务无法启动

查看 `/var/log/dolphinscheduler` 中对应角色的日志，根据错误信息检查配置文件。常见检查项如下。

- 检查 `conf/dolphinscheduler_env.sh` 中的 `JAVA_HOME`、`HADOOP_HOME` 等路径是否存在。
- 检查 `conf/common.properties` 中的 ZooKeeper 和数据目录配置。
- 检查元数据库连接配置，确认数据库可访问。
- 检查 `api-server/conf/application.yaml` 中的端口和上下文路径。

### Worker 未注册

在 ZooKeeper 中检查 `/dolphinscheduler/nodes/worker` 路径。路径下没有 Core 节点时，登录 Core 节点检查 Worker 进程状态和日志。

```bash
sh /home/dolphinscheduler/dolphinscheduler/bin/dolphinscheduler-daemon.sh status worker-server
```

确认 Core 节点可以访问 ZooKeeper，并检查 Worker 配置和日志中的报错。如果 Worker 进程不存在，使用 `dolphinscheduler-daemon.sh start worker-server` 启动。

### 任务执行失败

先在 Web UI 中打开失败的任务实例，查看任务日志和错误信息。再检查以下项目。

- 确认任务执行用户或租户具有读取作业文件、资源文件和 Hadoop 配置文件的权限。
- 确认任务执行用户具有目标 HDFS 目录或数据库的读写权限。
- 检查 Spark、Hive 等任务依赖的集群服务状态。YARN 应用可以在[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)中查看，HDFS 状态见[HDFS 运维管理](/uhadoop/developer/hdfs/operations)。
- 检查 Worker 日志中是否有资源不足或任务启动失败的错误。

DataX 作业失败时，检查 Shell 命令是否在 `/home/hadoop/conf` 目录执行，以及作业 JSON 和目标目录权限。排查方法见[DataX 作业配置与执行](/uhadoop/developer/datax/job)。

## 相关页面

以下页面提供 DolphinScheduler 及相关组件的说明。

- 服务角色、安装路径和登录方式见[DolphinScheduler 服务概览](/uhadoop/developer/dolphinscheduler/overview)。
- 工作流创建和任务配置见[DolphinScheduler 工作流与任务](/uhadoop/developer/dolphinscheduler/workflow)。
- 使用 Airflow 编排任务见[Airflow 服务概览](/uhadoop/developer/airflow/overview)。
- DataX 作业配置与调度集成见[DataX 作业配置与执行](/uhadoop/developer/datax/job)和[DataX 与调度集成](/uhadoop/developer/datax/integration)。
- Hive 运维见[Hive 运维管理](/uhadoop/developer/hive/operations)，Spark 运维见[Spark 运维与调优](/uhadoop/developer/spark/operations)，YARN 运维见[YARN 运维管理](/uhadoop/developer/yarn/operations)。
- 常见问题见[集群使用](/uhadoop/user/general)和[故障排查](/uhadoop/user/troubleshooting)。
