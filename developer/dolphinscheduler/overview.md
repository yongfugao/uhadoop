# DolphinScheduler概述

DolphinScheduler 是可视化的工作流调度系统。UHadoop 集群在 master1 节点部署 DolphinScheduler 3.1.9，用于定义工作流、编排任务依赖、配置定时调度和查看任务实例。文中 `uhadoop-******-master1` 和 `uhadoop-******-master2` 表示两个 Master 节点的主机名，`******` 为实际集群标识。

## 服务角色与端口

DolphinScheduler 的主要角色和依赖如下。

| 服务或组件 | 部署节点 | 端口 | 说明 |
| --- | --- | --- | --- |
| API Server | master1 | 12345 | 提供 HTTP 接口和 Web UI，上下文路径为 `/dolphinscheduler/` |
| Master Server | master1 | 5678，配置中也包含 5679 | 工作流调度和任务分配 |
| Worker Server | Core 节点 | 1234 | 执行任务，向 ZooKeeper 注册 |
| Alert Server | 以实际部署为准 | 50052 | 告警服务 |
| MySQL 元数据库 | master1 | 3306 | 数据库名称为 `dolphinscheduler`，保存工作流和调度元数据 |
| ZooKeeper | 集群 ZooKeeper | - | 服务注册，节点路径为 `/dolphinscheduler/nodes/master` 和 `/dolphinscheduler/nodes/worker` |
| HDFS 资源目录 | HDFS | - | 资源中心文件存储在 `/dolphinscheduler` 目录 |

Web UI 地址为 `http://<master1>:12345/dolphinscheduler/ui/`，其中 `<master1>` 为 master1 节点地址。访问前需要放通 master1 的 12345 端口或通过 EIP 访问，方法见[服务WebUI接入指南](/uhadoop/developer/webui)。

## 安装路径与运行环境

DolphinScheduler 安装在 `/home/dolphinscheduler/dolphinscheduler`，该路径是版本目录的软链接。进程用户为 `dolphinscheduler`。数据和日志目录如下。

| 路径 | 说明 |
| --- | --- |
| `/home/dolphinscheduler/dolphinscheduler` | 安装目录，包含 `bin/`、`conf/` 和各角色目录 |
| `/data/dolphinscheduler` | 数据目录，`common.properties` 中的 `data.basedir.path` |
| `/var/log/dolphinscheduler` | 日志目录，软链接到 `/data/.log/dolphinscheduler` |

## 配置文件与环境

配置文件位于安装目录下的 `conf/` 和各角色目录中。常用文件和用途如下。

| 文件 | 说明 |
| --- | --- |
| `conf/common.properties` | 公共配置，包含 HDFS 资源存储、ZooKeeper 注册等设置 |
| `conf/dolphinscheduler_env.sh` | 运行环境变量，包含 `JAVA_HOME`、数据库、Hadoop、Spark、Hive、Flink 和 Python 的路径 |
| `api-server/conf/application.yaml` | API Server 配置，端口为 `12345`，上下文路径为 `/dolphinscheduler/` |
| 各角色目录下的 `conf/` | Master、Worker 和 Alert Server 各自的服务配置 |

`common.properties` 中已配置以下内容。

- 资源存储类型为 HDFS，`resource.storage.upload.base.path=/dolphinscheduler`。
- `resource.hdfs.fs.defaultFS=hdfs://Ucluster`。
- `data.basedir.path=/data/dolphinscheduler`。

`dolphinscheduler_env.sh` 中已配置以下环境变量。

- `JAVA_HOME=/usr/java/latest`。
- `DATABASE=mysql`，数据源地址指向 master1 的 3306 端口和数据库 `dolphinscheduler`。
- `HADOOP_HOME=/home/hadoop`，`HADOOP_CONF_DIR=/home/hadoop/etc/hadoop`。
- `SPARK_HOME1=/home/hadoop/spark`，`SPARK_HOME2=/home/hadoop/spark`。
- `HIVE_HOME=/home/hadoop/hive`，`FLINK_HOME=/home/hadoop/flink`。
- `PYTHON_HOME=/usr/bin/python`。

配置文件修改后需要重启对应服务，步骤见[DolphinScheduler 高阶使用](/uhadoop/developer/dolphinscheduler/advanced)。

## 登录与健康检查

Web UI 的管理员账号为 `admin`，初始密码与集群密码相同，以实际部署为准。首次登录后建议修改密码。登录接口为 `http://<master1>:12345/dolphinscheduler/login`，使用表单参数 `userName` 和 `userPassword`。

API Server 健康检查地址为 `http://<master1>:12345/dolphinscheduler/actuator/health`。返回结果包含 `"status":"UP"` 表示服务正常。

```bash
curl http://<master1>:12345/dolphinscheduler/actuator/health
```

## Web UI 功能

Web UI 提供项目管理、工作流定义、工作流实例、任务实例、资源中心、数据源中心、监控中心和安全中心等功能。界面语言可能随浏览器或用户设置变化。

工作流创建和任务配置见[DolphinScheduler 基础使用](/uhadoop/developer/dolphinscheduler/basic)，调度与运维见[DolphinScheduler 高阶使用](/uhadoop/developer/dolphinscheduler/advanced)。

## 相关页面

- 工作流创建和任务配置见[DolphinScheduler 基础使用](/uhadoop/developer/dolphinscheduler/basic)。
- 服务启停、配置修改和排查操作见[DolphinScheduler 高阶使用](/uhadoop/developer/dolphinscheduler/advanced)。
- 使用建议见[DolphinScheduler 最佳实践](/uhadoop/developer/dolphinscheduler/best-practices)。
- 常见问题见[DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)。
- 使用 Airflow 编排任务见[Airflow概述](/uhadoop/developer/airflow/overview)。
- DataX 调度集成见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)，HDFS 文件操作见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)，YARN 查看见[YARN概述](/uhadoop/developer/yarn/overview)。
- Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)，集群故障排查见[故障排查](/uhadoop/user/troubleshooting)。
