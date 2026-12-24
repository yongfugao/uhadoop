# Airflow 高阶使用

本文介绍 Airflow 的 DAG 控制流、服务管理、日志、用户管理和元数据备份。Airflow 部署在 master1 节点，服务进程以 `hadoop` 用户运行。

## DAG 控制流

### 任务触发规则和依赖

`depends_on_past=True` 表示当前任务依赖上一次 DAG 运行中同一任务的成功状态。`trigger_rule` 控制任务的触发条件，常用取值包括 `all_success`、`all_failed`、`one_success` 和 `all_done`。

### 分支任务

使用 `BranchPythonOperator` 或 `BaseBranchOperator` 可以根据条件选择后续执行的分支任务。示例见[Airflow 官方教程](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/task_flow.html)。

### 任务分组

使用 `TaskGroup` 将相关任务分组，便于在 Web UI 中查看和管理。示例见[Airflow 代码示例](/uhadoop/developer/airflow/code-example)。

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

DAG 导入错误可以通过命令行查看，命令环境见[Airflow 快速开始](/uhadoop/developer/airflow/quick-start)。

```bash
airflow dags list-import-errors
```

## 管理用户和密码

Airflow 使用 Flask-AppBuilder 数据库认证。执行以下命令加载 Airflow 命令行环境并查看用户列表。

```bash
su -s /bin/bash hadoop
export AIRFLOW_HOME=/home/hadoop/airflow
export PATH=$(ls -d /home/hadoop/.conda/envs/airflow*/bin | head -1):$PATH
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

- [Airflow概述](/uhadoop/developer/airflow/overview)介绍部署拓扑和访问方式。
- [Airflow 快速开始](/uhadoop/developer/airflow/quick-start)介绍 DAG 部署和测试流程。
- [Airflow 代码示例](/uhadoop/developer/airflow/code-example)介绍调度和任务依赖示例。
- [Airflow 关键配置](/uhadoop/developer/airflow/key-configuration)介绍 `airflow.cfg` 配置项。
- [Airflow 最佳实践](/uhadoop/developer/airflow/best-practices)介绍开发和运维建议。
- [Airflow 常见问题](/uhadoop/developer/airflow/faq)汇总常见故障处理。
- [服务管理](/uhadoop/guide/service/index)提供控制台服务管理入口。
