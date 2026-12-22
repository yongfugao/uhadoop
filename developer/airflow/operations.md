# Airflow 运维管理

本文介绍 Airflow 2.10.5 的服务管理、日志查看、配置修改、用户管理和常见故障处理。Airflow 部署在 master1 节点，服务进程以 `hadoop` 用户运行。文中 `uhadoop-******-master1` 表示 master1 节点的主机名，`******` 为实际集群标识。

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

DAG 导入错误可以通过命令行查看，命令环境见[Airflow DAG 开发与部署](/uhadoop/developer/airflow/dag)。

```bash
airflow dags list-import-errors
```

## 配置文件与端口

配置文件位于 `/home/hadoop/airflow` 目录。常用文件和用途如下。

| 文件 | 说明 |
| --- | --- |
| `airflow.cfg` | Airflow 主配置，包含 DAG 目录、日志目录、执行器、时区和元数据库配置 |
| `webserver_config.py` | Webserver 认证配置，使用 Flask-AppBuilder 数据库认证 |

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

Airflow 使用 Flask-AppBuilder 数据库认证。执行以下命令加载 Airflow 命令行环境。

```bash
su -s /bin/bash hadoop
export AIRFLOW_HOME=/home/hadoop/airflow
export PATH=/home/hadoop/.conda/envs/airflow-2.10.5/bin:$PATH
```

查看用户列表。

```bash
airflow users list
```

用户列表包含管理员用户 `admin`，角色为 `Admin`。重置 `admin` 密码可以使用以下命令，将 `<new-password>` 替换为新密码。

```bash
airflow users reset-password -u admin -p '<new-password>'
```

`airflow users reset-password` 还支持 `--use-random-password` 选项。密码不要写入文档、脚本或代码仓库。Web UI 登录地址为 `http://<master1>:8999`。

## 备份元数据

Airflow 的元数据保存在 master1 本地的 MySQL 数据库中，包含 DAG 运行记录、任务状态和用户信息。升级或修改配置前先备份该数据库。备份操作在业务低峰期执行，并控制备份文件的访问权限。

## 常见故障处理

### DAG 未显示

确认 DAG 文件位于 `/home/hadoop/airflow/dags` 目录，文件所有者为 `hadoop`，Scheduler 进程可以读取该文件。执行以下命令检查 DAG 加载结果。

```bash
airflow dags list
airflow dags list-import-errors
```

等待 Scheduler 完成解析后再次查看。如果仍然没有显示，检查 `scheduler.log` 中的解析错误和文件权限。

### DAG 导入错误

执行 `airflow dags list-import-errors` 查看错误堆栈。常见原因包括 Python 语法错误、缺少依赖包和导入路径错误。确认 DAG 使用的 Python 依赖已安装到 `/home/hadoop/.conda/envs/airflow-2.10.5` 环境，修正 DAG 文件后等待 Scheduler 重新解析。

### Web UI 无法访问

先确认 master1 的 8999 端口已开放，访问端可以通过 EIP 或防火墙访问该端口。访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

在 master1 上执行 `service airflow-webserver status` 查看服务状态，并检查 `webserver.log`。健康检查地址为 `http://localhost:8999/health`，返回 HTTP 200 表示 Webserver 正常。服务异常时执行 `service airflow-webserver restart`。

### 任务执行失败

在 Web UI 中打开 DAG 运行和任务实例，查看任务日志。也可以在 `/var/log/airflow` 目录中查看对应日志。

检查以下项目。

- 检查任务的 `bash_command` 或 Python 代码是否正确，命令中的路径是否存在。
- 检查任务执行用户和文件权限。Airflow 服务以 `hadoop` 用户运行，LocalExecutor 在 master1 上执行任务。
- 检查外部命令依赖的集群服务状态。提交到 YARN 的作业见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)，HDFS 状态见[HDFS 运维管理](/uhadoop/developer/hdfs/operations)。
- 检查 master1 的内存和 CPU 资源是否充足。任务在 master1 本地执行，资源不足会导致任务失败或等待。

使用 BashOperator 调用 DataX 时，确认命令先进入 `/home/hadoop/conf`，并确认执行用户可以读取作业 JSON 和 Hadoop 配置文件。示例见[DataX 与调度集成](/uhadoop/developer/datax/integration)。

## 相关页面

以下页面提供 Airflow 及相关组件的说明。

- 服务角色、安装路径和访问方式见[Airflow 服务概览](/uhadoop/developer/airflow/overview)。
- DAG 编写、部署和测试见[Airflow DAG 开发与部署](/uhadoop/developer/airflow/dag)。
- DataX 与调度集成见[DataX 与调度集成](/uhadoop/developer/datax/integration)，DataX 作业配置见[DataX 作业配置与执行](/uhadoop/developer/datax/job)。
- Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)，集群服务管理见[服务管理](/uhadoop/guide/service/index)。
- 常见问题见[集群使用](/uhadoop/user/general)和[故障排查](/uhadoop/user/troubleshooting)。
