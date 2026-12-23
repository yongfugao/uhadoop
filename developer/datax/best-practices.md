# DataX 最佳实践

本文介绍在 Airflow 和 DolphinScheduler 中调度 DataX 作业的方法，以及执行环境、权限和日志方面的建议。文中 `uhadoop-******-master1` 表示 master1 节点的主机名，`******` 为实际集群标识。

## 执行准备

DataX 是命令行工具，调度系统通过命令行调用 `/home/hadoop/datax/bin/datax.py`。调度前确认以下事项。

- 执行用户为 `hadoop`，或具有访问 `/home/hadoop/datax`、`/home/hadoop/conf` 和作业 JSON 文件的权限。
- 作业 JSON 文件放在调度执行节点可读取的路径。Airflow 任务由 master1 上的 LocalExecutor 执行，DolphinScheduler 任务由 Core 节点上的 Worker 执行。
- 涉及 HDFS 的 DataX 作业先进入 `/home/hadoop/conf` 再执行命令，使 Hadoop 配置文件位于 DataX 的 classpath 中。
- HDFS 目标目录提前创建，并确认执行用户具有读写权限。
- 作业配置使用绝对路径，避免依赖调度任务的工作目录。

## 在 Airflow 中调度 DataX

Airflow 使用 `BashOperator` 执行 DataX 命令。DAG 文件放在 master1 的 `/home/hadoop/airflow/dags` 目录，文件所有者为 `hadoop`。DAG 的编写和部署方法见[Airflow 快速开始](/uhadoop/developer/airflow/quick-start)。

以下 DAG 包含一个 `datax` 任务，任务执行 DataX 作业。将 `/path/to/job.json` 替换为实际作业文件路径。

```python
from datetime import datetime
from airflow import DAG
from airflow.operators.bash import BashOperator

with DAG(
    dag_id="datax_job",
    start_date=datetime(2026, 1, 1),
    schedule=None,
    catchup=False,
    tags=["datax"],
) as dag:
    datax = BashOperator(
        task_id="datax",
        bash_command="cd /home/hadoop/conf && python /home/hadoop/datax/bin/datax.py /path/to/job.json",
    )
```

`schedule=None` 表示手动触发。需要按时间调度时，将 `schedule` 改为 cron 表达式或 `@daily` 等预设值，并设置 `catchup=False` 避免补跑历史调度。

将 DAG 文件保存到 `/home/hadoop/airflow/dags`，等待 Scheduler 解析。使用以下命令检查 DAG 和任务，并手动触发运行。

```bash
airflow dags list
airflow tasks list datax_job
airflow dags unpause datax_job
airflow dags trigger datax_job
```

如果 DAG 已暂停，先执行 `airflow dags unpause datax_job` 恢复，再触发运行。执行任务的日志可以在 Airflow Web UI 中查看，服务日志和任务日志路径见[Airflow 高阶使用](/uhadoop/developer/airflow/advanced)。Airflow 命令行环境设置见[Airflow 快速开始](/uhadoop/developer/airflow/quick-start)。

## 在 DolphinScheduler 中调度 DataX

DolphinScheduler 调度 DataX 有两种方式。当前集群的 `conf/dolphinscheduler_env.sh` 默认没有设置 `DATAX_LAUNCHER`，推荐使用 Shell 任务直接调用 DataX。

### 使用 Shell 任务

在 DolphinScheduler 工作流中添加 Shell 任务，脚本内容如下。

```bash
cd /home/hadoop/conf && python /home/hadoop/datax/bin/datax.py /path/to/job.json
```

将 `/path/to/job.json` 替换为 Worker 节点可读取的作业文件路径。任务由 Core 节点上的 Worker 执行，执行用户需要能读取作业 JSON、Hadoop 配置文件和 DataX 安装目录。工作流创建和上线方法见[DolphinScheduler 快速开始](/uhadoop/developer/dolphinscheduler/quick-start)。

### 配置 DataX 任务类型

DolphinScheduler 的 DataX 任务类型需要 `DATAX_LAUNCHER` 和 `PYTHON_LAUNCHER` 环境变量。当前集群默认未设置这两个变量。需要使用 DataX 任务类型时，编辑 master1 上的 `/home/dolphinscheduler/dolphinscheduler/conf/dolphinscheduler_env.sh`，添加以下环境变量。

```bash
export DATAX_LAUNCHER=/home/hadoop/datax/bin/datax.py
export PYTHON_LAUNCHER=/usr/bin/python
```

保存后重启 DolphinScheduler 的相关服务使环境变量生效，服务重启方法见[DolphinScheduler 配置指引](/uhadoop/developer/dolphinscheduler/configuration-guide)。重启后可以在工作流中使用 DataX 任务节点，参数按 DataX 插件配置填写。

## 日志与失败处理

Airflow 的 `BashOperator` 输出和任务日志写入 Airflow 任务日志，任务状态和日志在 Web UI 中查看。DolphinScheduler 的 Shell 任务输出记录在任务实例日志中。

DataX 自身日志写入执行节点上的 `/home/hadoop/datax/log/<YYYY-MM-DD>/` 目录。执行节点为 Airflow 的 master1，或 DolphinScheduler Worker 所在的 Core 节点。

同步失败时，先查看调度任务日志中的 DataX 汇总和错误信息，再查看 DataX 日志目录和 HDFS 目标目录。调度系统会将失败任务标记为失败，建议在调度系统中配置失败告警，并在任务中使用明确的作业文件路径和输出日志，便于定位问题。

## 编写调度作业的建议

- 使用绝对路径指定 DataX 脚本和作业 JSON。
- 在命令中显式执行 `cd /home/hadoop/conf`，保证 HDFS 作业可以解析 `hdfs://Ucluster`。
- 提前创建 HDFS 目录，并给执行用户授予读写权限。清理测试数据时使用明确路径。
- 在作业 JSON 中设置 `job.setting.errorLimit`，控制允许的失败记录数和比例。
- 配置重试前确认作业的幂等性。`hdfswriter` 会在文件名后追加 `__<uuid>` 后缀，重跑会产生新的文件，按需清理或调整写入目录。
- 控制 `job.setting.speed.channel` 并发数，避免对源端、目标端或执行节点造成过大压力。
- 将作业 JSON 和执行日志放在执行用户可读的路径，作业文件中的数据库密码不要写入文档或代码仓库。

## 相关页面

- 版本、运行环境和插件见[DataX概述](/uhadoop/developer/datax/overview)。
- 作业结构、验证示例和结果查看见[DataX 基础使用](/uhadoop/developer/datax/basic)。
- HDFS 写入示例、MySQL 到 HDFS 模板和运行参数见[DataX 高阶使用](/uhadoop/developer/datax/advanced)。
- 常见错误处理见[DataX 常见问题](/uhadoop/developer/datax/faq)。
- Airflow 配置见[Airflow概述](/uhadoop/developer/airflow/overview)，DAG 部署见[Airflow 快速开始](/uhadoop/developer/airflow/quick-start)，服务运维见[Airflow 高阶使用](/uhadoop/developer/airflow/advanced)。
- DolphinScheduler 配置见[DolphinScheduler概述](/uhadoop/developer/dolphinscheduler/overview)，工作流创建见[DolphinScheduler 快速开始](/uhadoop/developer/dolphinscheduler/quick-start)，服务重启见[DolphinScheduler 配置指引](/uhadoop/developer/dolphinscheduler/configuration-guide)。
- HDFS 命令见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)，故障排查见[故障排查](/uhadoop/user/troubleshooting)。
