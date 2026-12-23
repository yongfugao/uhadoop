# Airflow 高阶使用

本文介绍 Airflow 2.10.5 的服务管理、日志查看、配置修改、用户管理和元数据备份。Airflow 部署在 master1 节点，服务进程以 `hadoop` 用户运行。文中 `uhadoop-******-master1` 表示 master1 节点的主机名，`******` 为实际集群标识。

## 服务管理

Webserver 和 Scheduler 由 `/etc/init.d/airflow-webserver` 和 `/etc/init.d/airflow-scheduler` 管理。在 master1 节点执行以下命令查看状态或重启服务。

```bash
service airflow-webserver status
service airflow-webserver restart
service airflow-scheduler status
service airflow-scheduler restart
```

服务进程以 `hadoop` 用户运行。Webserver 使用 `8999` 端口。修改配置后重启对应服务使配置生效。集群服务的管理入口见[服务管理](/uhadoop/guide/service/index)，页面中可用的服务操作以控制台显示为准。

## 查看日志

Airflow 的日志目录为 `/var/log/airflow`，该路径软链接到 `/data/.log/airflow`。常用日志文件如下。

| 日志 | 说明 |
| --- | --- |
| `webserver.log` | Webserver 服务日志，用于排查 Web 访问和登录问题 |
| `scheduler.log` | Scheduler 服务日志，用于排查 DAG 解析和调度问题 |

DAG 运行日志和任务执行日志位于 `/var/log/airflow` 目录下，具体路径由 `airflow.cfg` 中的日志配置决定。任务日志也可以在 Web UI 中查看。

DAG 导入错误可以通过命令行查看，命令环境见[Airflow 基础使用](/uhadoop/developer/airflow/basic)。

```bash
airflow dags list-import-errors
```

## 配置与端口

配置文件位于 `/home/hadoop/airflow` 目录，主要包括 `airflow.cfg` 和 `webserver_config.py`。`airflow.cfg` 是主配置，包含 DAG 目录、日志目录、执行器、时区和元数据库配置。`webserver_config.py` 是 Webserver 认证配置，使用 Flask-AppBuilder 数据库认证。

`airflow.cfg` 中的主要配置如下。

| 配置项 | 当前值 |
| --- | --- |
| `dags_folder` | `/home/hadoop/airflow/dags` |
| `base_log_folder` | `/var/log/airflow` |
| `executor` | `LocalExecutor` |
| `default_timezone` | `Asia/Shanghai` |
| `load_examples` | `False` |

Airflow 的元数据保存在 master1 本地的 MySQL 数据库中。`airflow.cfg` 包含数据库连接配置，查看和修改时注意文件权限，不要将连接信息写入文档或提交到代码仓库。

Webserver 的监听端口为 `8999`，端口设置在 `/etc/init.d/airflow-webserver` 启动脚本中。修改 `airflow.cfg` 后重启 Webserver 和 Scheduler。修改 `webserver_config.py` 后重启 Webserver。Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

## 管理用户和密码

Airflow 使用 Flask-AppBuilder 数据库认证。执行以下命令加载 Airflow 命令行环境并查看用户列表。

```bash
su -s /bin/bash hadoop
export AIRFLOW_HOME=/home/hadoop/airflow
export PATH=/home/hadoop/.conda/envs/airflow-2.10.5/bin:$PATH
airflow users list
```

用户列表包含管理员用户 `admin`，角色为 `Admin`。重置 `admin` 密码可以使用以下命令，将 `<new-password>` 替换为新密码。

```bash
airflow users reset-password -u admin -p '<new-password>'
```

`airflow users reset-password` 还支持 `--use-random-password` 选项。密码不要写入文档、脚本或代码仓库。Web UI 登录地址为 `http://<master1>:8999`。

## 备份元数据

Airflow 的元数据保存在 master1 本地的 MySQL 数据库中，包含 DAG 运行记录、任务状态和用户信息。升级或修改配置前先备份该数据库。备份操作在业务低峰期执行，并控制备份文件的访问权限。

## 相关页面

- 服务角色、部署拓扑和访问方式见[Airflow概述](/uhadoop/developer/airflow/overview)。
- DAG 编写、部署和测试见[Airflow 基础使用](/uhadoop/developer/airflow/basic)。
- DAG 开发和运维建议见[Airflow 最佳实践](/uhadoop/developer/airflow/best-practices)。
- 常见问题见[Airflow 常见问题](/uhadoop/developer/airflow/faq)。
- DataX 调度集成见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)，作业配置见[DataX 基础使用](/uhadoop/developer/datax/basic)。
- Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)，集群服务管理见[服务管理](/uhadoop/guide/service/index)。
- 集群故障排查见[故障排查](/uhadoop/user/troubleshooting)。
