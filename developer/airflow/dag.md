# Airflow DAG 开发与部署

本文介绍在 UHadoop 集群编写、部署和测试 Airflow 2.10.5 DAG。DAG 文件放在 master1 的 `/home/hadoop/airflow/dags` 目录。文中 `uhadoop-******-master1` 表示 master1 节点的主机名，`******` 为实际集群标识。

## 准备 Airflow 命令行环境

在 master1 上以 `hadoop` 用户执行以下命令设置环境变量。

```bash
su -s /bin/bash hadoop
export AIRFLOW_HOME=/home/hadoop/airflow
export PATH=/home/hadoop/.conda/envs/airflow-2.10.5/bin:$PATH
airflow version
```

`airflow version` 输出 `2.10.5`。Airflow 使用 `/home/hadoop/.conda/envs/airflow-2.10.5` conda 环境和 Python 3.10。后续 `airflow` 命令都需要先加载该环境。

## 编写 DAG 文件

以下 DAG 示例包含一个 `BashOperator` 任务，任务执行 `echo hello_airflow`。在 Airflow 2.10.5 中，`BashOperator` 从 `airflow.operators.bash` 导入。

```python
from datetime import datetime
from airflow import DAG
from airflow.operators.bash import BashOperator

with DAG(
    dag_id="hello_dag",
    start_date=datetime(2026, 1, 1),
    schedule=None,
    catchup=False,
    tags=["doc"],
) as dag:
    hello = BashOperator(
        task_id="hello",
        bash_command="echo hello_airflow",
    )
```

`dag_id` 是 DAG 的唯一标识。`schedule=None` 表示不自动调度，只支持手动触发。`catchup=False` 表示不补跑历史时间段的调度。`start_date` 是 DAG 的起始日期，`tags` 用于在 Web UI 中筛选 DAG。

## 部署 DAG 文件

将 DAG 文件保存到 master1 的 `/home/hadoop/airflow/dags` 目录，例如 `/home/hadoop/airflow/dags/hello_dag.py`。确认文件所有者为 `hadoop`，Scheduler 进程可以读取该文件。

```bash
chown hadoop /home/hadoop/airflow/dags/hello_dag.py
```

Scheduler 会自动解析 DAG 目录中的文件，不需要重启服务。等待 Scheduler 完成解析后，使用以下命令检查加载结果。

```bash
airflow dags list
airflow dags list-import-errors
```

`airflow dags list` 的输出中出现 `hello_dag` 表示 DAG 加载成功。`airflow dags list-import-errors` 用于查看导入失败的 DAG 和错误信息。如果 DAG 未显示或存在导入错误，检查 Python 语法、依赖包和 Scheduler 日志。

## 测试和触发 DAG

使用以下命令查看 DAG 的任务列表。

```bash
airflow tasks list hello_dag
```

输出包含任务 `hello`。使用 `airflow dags test` 在命令行执行一次 DAG，验证任务可以正常运行。

```bash
airflow dags test hello_dag 2026-12-22
```

执行成功时，任务日志包含 `hello_airflow`，任务状态为 success。在命令行手动触发一次 DAG 运行前，确认 DAG 未处于暂停状态。如果 DAG 已暂停，先执行 `airflow dags unpause hello_dag` 恢复。

```bash
airflow dags unpause hello_dag
airflow dags trigger hello_dag
```

运行状态和任务日志可以在 Web UI 中查看。DAG 运行日志位于 `/var/log/airflow`，具体路径由 `airflow.cfg` 中的日志配置决定。服务日志和日志目录说明见[Airflow 运维管理](/uhadoop/developer/airflow/operations)。

## 调度配置

`schedule` 控制 DAG 的调度方式。常用取值如下。

- `None` 表示不自动调度，只能手动触发。
- cron 表达式表示按时间调度，例如 `0 2 * * *` 表示每天 02:00 执行。
- `@daily` 是常用的预设调度值，表示每天执行一次。

例如，以下写法让 DAG 每天 02:00 调度。

```python
with DAG(
    dag_id="daily_example",
    start_date=datetime(2026, 1, 1),
    schedule="0 2 * * *",
    catchup=False,
) as dag:
    hello = BashOperator(
        task_id="hello",
        bash_command="echo hello_airflow",
    )
```

集群 `airflow.cfg` 中的 `default_timezone` 为 `Asia/Shanghai`，调度时间按该时区计算。`catchup=False` 防止 Scheduler 在首次启用 DAG 时补跑 `start_date` 到当前时间之间的所有调度。需要补跑历史调度时再按需调整该设置。

## 开发注意事项

编写和部署 DAG 时，注意以下事项。

- 任务应具有幂等性，重复执行时不会产生重复数据或错误结果。
- 避免在 DAG 解析阶段执行耗时操作，不要在 Scheduler 中做重型计算。
- 任务由 LocalExecutor 在 master1 上执行。重计算任务考虑 master1 的资源限制，优先提交到 YARN 或其他集群计算组件，提交方法见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)。
- DAG 或任务需要的 Python 依赖安装到 `/home/hadoop/.conda/envs/airflow-2.10.5` conda 环境中。
- 在任务中输出关键日志，便于在 Web UI 和日志目录中排查问题。DataX 等外部命令的日志也需要保留。
- 使用 DataX 同步数据时，先进入 `/home/hadoop/conf` 再执行命令，示例见[DataX 与调度集成](/uhadoop/developer/datax/integration)。

## 相关页面

以下页面提供 Airflow 及相关组件的说明。

- 服务角色、访问方式和配置见[Airflow 服务概览](/uhadoop/developer/airflow/overview)。
- 服务启停、日志查看和用户管理见[Airflow 运维管理](/uhadoop/developer/airflow/operations)。
- DataX 与 Airflow 集成示例见[DataX 与调度集成](/uhadoop/developer/datax/integration)，作业配置见[DataX 作业配置与执行](/uhadoop/developer/datax/job)。
- 常见问题见[集群使用](/uhadoop/user/general)和[故障排查](/uhadoop/user/troubleshooting)。
