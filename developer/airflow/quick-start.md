# Airflow 快速开始

本文介绍在 UHadoop 集群部署和运行第一个 Airflow DAG。文中 `uhadoop-******-master1` 表示 master1 节点的主机名，`******` 为实际集群标识。

## 准备工作

确认集群已安装 Airflow 且 Webserver 正常运行。Web UI 地址为 `http://<master1>:8999`，管理员用户为 `admin`，访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)和[Airflow概述](/uhadoop/developer/airflow/overview)。

在 master1 上以 `hadoop` 用户设置 Airflow 命令行环境。

```bash
su -s /bin/bash hadoop
export AIRFLOW_HOME=/home/hadoop/airflow
export PATH=$(ls -d /home/hadoop/.conda/envs/airflow*/bin | head -1):$PATH
airflow version
```

`airflow version` 输出 Airflow 版本号，确认命令可用。后续执行 `airflow` 命令前需要先加载该环境。

## 编写并上传 DAG

创建 DAG 文件 `hello_dag.py`，包含一个 `BashOperator` 任务。

```python
from datetime import datetime
from airflow import DAG
from airflow.operators.bash import BashOperator

with DAG(
    dag_id="hello_dag",
    start_date=datetime(2026, 1, 1),
    schedule=None,
    catchup=False,
    tags=["example"],
) as dag:
    hello = BashOperator(
        task_id="hello",
        bash_command="echo hello_airflow",
    )
```

将文件上传到 `/home/hadoop/airflow/dags` 目录，并确认文件所有者为 `hadoop`。

```bash
chown hadoop /home/hadoop/airflow/dags/hello_dag.py
```

Scheduler 会自动解析 DAG 目录中的文件，不需要重启服务。等待 Scheduler 完成解析后检查加载结果。

```bash
airflow dags list
airflow dags list-import-errors
```

`airflow dags list` 的输出中出现 `hello_dag` 表示 DAG 加载成功。如果 DAG 未显示或存在导入错误，检查 Python 语法、依赖包和 Scheduler 日志。

## 测试和触发 DAG

使用以下命令查看 DAG 的任务列表并测试执行。

```bash
airflow tasks list hello_dag
airflow dags test hello_dag 2026-12-22
```

执行成功时，任务日志包含 `hello_airflow`，任务状态为 success。在 Web UI 中可以触发和查看 DAG 运行状态。命令行触发前如果 DAG 已暂停，先执行 `airflow dags unpause hello_dag` 恢复。

```bash
airflow dags unpause hello_dag
airflow dags trigger hello_dag
```

DAG 运行日志位于 `/var/log/airflow`，具体路径由 `airflow.cfg` 中的日志配置决定。更多代码示例和配置说明见[Airflow 代码示例](/uhadoop/developer/airflow/code-example)和[Airflow 关键配置](/uhadoop/developer/airflow/key-configuration)。

## 相关页面

- [Airflow概述](/uhadoop/developer/airflow/overview)介绍部署拓扑和访问方式。
- [Airflow 代码示例](/uhadoop/developer/airflow/code-example)介绍调度和任务依赖示例。
- [Airflow 关键配置](/uhadoop/developer/airflow/key-configuration)介绍 `airflow.cfg` 配置项。
- [Airflow 高阶使用](/uhadoop/developer/airflow/advanced)介绍 DAG 控制流、服务管理和用户管理。
- [Airflow 最佳实践](/uhadoop/developer/airflow/best-practices)介绍 DAG 开发和运维建议。
- [Airflow 常见问题](/uhadoop/developer/airflow/faq)汇总常见故障处理。
