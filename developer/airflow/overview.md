# Airflow 服务概览

Apache Airflow 是工作流编排和调度平台，通过 DAG 定义任务依赖和调度计划。UHadoop 集群在 master1 节点安装 Airflow 2.10.5，Webserver、Scheduler 和任务执行进程以 `hadoop` 用户运行。文中 `uhadoop-******-master1` 表示 master1 节点的主机名，`******` 为实际集群标识。

## 服务角色与端口

Airflow 的主要服务、目录和依赖如下。

| 服务或组件 | 部署节点 | 端口或路径 | 说明 |
| --- | --- | --- | --- |
| Webserver | master1 | 8999 | Web 管理界面，访问地址为 `http://<master1>:8999` |
| Scheduler | master1 | - | 解析 DAG 并按调度计划触发任务 |
| LocalExecutor | master1 | - | 在 master1 本地执行任务 |
| 元数据库 | master1 | MySQL | 保存 DAG 运行、任务状态和用户信息，连接配置位于 `airflow.cfg` |
| DAG 目录 | master1 | `/home/hadoop/airflow/dags` | 放置 DAG Python 文件 |
| 日志目录 | master1 | `/var/log/airflow` | Webserver、Scheduler 和任务运行日志 |

## 安装路径与运行环境

Airflow 安装在 master1 的 `/home/hadoop/airflow` 目录，运行用户为 `hadoop`。目录内容如下。

| 文件或目录 | 说明 |
| --- | --- |
| `airflow.cfg` | Airflow 主配置文件 |
| `webserver_config.py` | Webserver 认证配置 |
| `dags/` | DAG 文件目录 |
| `logs/` | 安装目录下的日志目录 |
| `plugins/` | 自定义插件目录 |

Airflow 使用 conda 环境 `/home/hadoop/.conda/envs/airflow-2.10.5`，Python 版本为 3.10。Airflow 命令行工具位于该环境的 `bin` 目录中。

## 配置与日志

`airflow.cfg` 中的主要配置如下。

| 配置项 | 当前值 | 说明 |
| --- | --- | --- |
| `dags_folder` | `/home/hadoop/airflow/dags` | DAG 文件目录 |
| `base_log_folder` | `/var/log/airflow` | 日志目录，该路径软链接到 `/data/.log/airflow` |
| `executor` | `LocalExecutor` | 在 master1 本地执行任务 |
| `default_timezone` | `Asia/Shanghai` | 默认时区 |
| `load_examples` | `False` | 不加载示例 DAG |

Airflow 的元数据保存在 master1 本地的 MySQL 数据库中，Airflow 通过 `airflow.cfg` 连接该数据库。日志写入 `/var/log/airflow`，包括 `webserver.log` 和 `scheduler.log`。DAG 运行和任务日志也位于该目录下，实际路径由 `airflow.cfg` 中的日志配置决定。

## 访问 Web UI 与登录

Web UI 地址为 `http://<master1>:8999`，其中 `<master1>` 为 master1 节点地址。访问前需要放通 master1 的 8999 端口或通过 EIP 访问，方法见[服务WebUI接入指南](/uhadoop/developer/webui)。访问根路径会跳转到登录页面。

Webserver 使用 Flask-AppBuilder 数据库认证。系统中有管理员用户 `admin`，角色为 `Admin`。管理员密码在集群部署时设置，忘记密码时可以重置，方法见[Airflow 运维管理](/uhadoop/developer/airflow/operations)。

Webserver 的健康检查地址为 `http://localhost:8999/health`。在 master1 上访问该地址返回 HTTP 200 表示 Webserver 正常。

## 服务管理

Webserver 和 Scheduler 由 `/etc/init.d/airflow-webserver` 和 `/etc/init.d/airflow-scheduler` 管理，服务进程以 `hadoop` 用户运行。服务状态查看和重启命令见[Airflow 运维管理](/uhadoop/developer/airflow/operations)。

Webserver 使用 `8999` 端口启动。访问方式除 EIP 和防火墙外，也可以在集群内通过 `localhost:8999` 检查服务。

## 编写第一个 DAG

DAG 文件放在 master1 的 `/home/hadoop/airflow/dags` 目录下。Scheduler 会自动解析该目录中的 DAG 文件。DAG 示例、部署和测试方法见[Airflow DAG 开发与部署](/uhadoop/developer/airflow/dag)。

## 相关页面

以下页面提供 Airflow 的概览、开发和运维说明。

- DAG 编写、部署和测试见[Airflow DAG 开发与部署](/uhadoop/developer/airflow/dag)。
- 服务启停、日志、配置和用户管理见[Airflow 运维管理](/uhadoop/developer/airflow/operations)。
- Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。
- 集群使用说明见[集群使用](/uhadoop/user/general)，故障排查见[故障排查](/uhadoop/user/troubleshooting)。
- 使用 DataX 同步数据见[DataX 服务概览](/uhadoop/developer/datax/overview)和[DataX 与调度集成](/uhadoop/developer/datax/integration)。
