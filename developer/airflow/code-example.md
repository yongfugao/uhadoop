# Airflow 代码示例

本文介绍 Airflow DAG 的调度配置和任务依赖示例。编写和部署基础流程见[Airflow 快速开始](/uhadoop/developer/airflow/quick-start)。

## 定时调度示例

`schedule` 控制 DAG 的调度方式。`None` 表示不自动调度，cron 表达式表示按时间调度，`@daily` 表示每天执行一次。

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

以上示例表示每天 02:00 调度。集群 `airflow.cfg` 中的 `default_timezone` 为 `Asia/Shanghai`，调度时间按该时区计算。`catchup=False` 防止 Scheduler 在首次启用 DAG 时补跑历史调度。

## 任务依赖示例

使用 `>>` 设置任务执行顺序，使用 `trigger_rule` 设置上游任务的触发规则。

```python
from airflow import DAG
from airflow.operators.bash import BashOperator

with DAG(
    dag_id="dependency_example",
    start_date=datetime(2026, 1, 1),
    schedule=None,
    catchup=False,
) as dag:
    extract = BashOperator(task_id="extract", bash_command="echo extract")
    transform = BashOperator(
        task_id="transform",
        bash_command="echo transform",
        trigger_rule="all_success",
    )
    extract >> transform
```

常用 `trigger_rule` 包括 `all_success`、`all_failed`、`one_success` 和 `all_done`。

## 任务分组示例

使用 `TaskGroup` 将相关任务分组，便于在 Web UI 中查看和管理。

```python
from airflow.utils.task_group import TaskGroup

with DAG(
    dag_id="group_example",
    start_date=datetime(2026, 1, 1),
    schedule=None,
    catchup=False,
) as dag:
    with TaskGroup("etl") as etl:
        extract = BashOperator(task_id="extract", bash_command="echo extract")
        transform = BashOperator(task_id="transform", bash_command="echo transform")
        extract >> transform
```

## 任务重试与超时

通过 `default_args` 配置任务默认重试次数和重试间隔，通过 `execution_timeout` 限制单个任务的最长运行时间。任务运行在 master1 的 LocalExecutor 中，耗时较长的计算任务建议提交到 YARN。

```python
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.python import PythonOperator

def process():
    print("process data")

with DAG(
    dag_id="retry_example",
    start_date=datetime(2026, 1, 1),
    schedule=None,
    catchup=False,
    default_args={
        "owner": "hadoop",
        "retries": 2,
        "retry_delay": timedelta(minutes=5),
    },
) as dag:
    task = PythonOperator(
        task_id="process",
        python_callable=process,
        execution_timeout=timedelta(minutes=30),
    )
```

重试会重新执行整个任务，任务应保持幂等。DAG 开发建议见[Airflow 最佳实践](/uhadoop/developer/airflow/best-practices)。

## 使用 BashOperator 调用 DataX

Airflow 可以使用 `BashOperator` 执行 DataX 命令。以下示例先进入 `/home/hadoop/conf`，再执行 DataX 作业。

```python
datax = BashOperator(
    task_id="datax",
    bash_command="cd /home/hadoop/conf && python /home/hadoop/datax/bin/datax.py /path/to/job.json",
)
```

将 `/path/to/job.json` 替换为实际作业文件路径。完整集成示例见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)。

## 相关页面

- [Airflow 快速开始](/uhadoop/developer/airflow/quick-start)介绍 DAG 部署和测试流程。
- [Airflow 关键配置](/uhadoop/developer/airflow/key-configuration)介绍 Airflow 配置项。
- [Airflow 高阶使用](/uhadoop/developer/airflow/advanced)介绍 DAG 控制流和服务管理。
- [Airflow 最佳实践](/uhadoop/developer/airflow/best-practices)介绍开发和运维建议。
- [DataX 最佳实践](/uhadoop/developer/datax/best-practices)介绍 DataX 调度集成。
- [Airflow 常见问题](/uhadoop/developer/airflow/faq)汇总常见故障处理。
