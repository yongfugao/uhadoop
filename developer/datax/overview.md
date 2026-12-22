# DataX 服务概览

DataX 是异构数据源离线同步工具，通过读取插件和写入插件在数据源之间同步数据。UHadoop 集群安装 DataX 202303，只提供命令行工具，没有常驻服务。文中 `uhadoop-******-master1` 表示 master1 节点的主机名，`******` 为实际集群标识。

## 版本与运行环境

DataX 的版本和运行方式如下。

| 项目 | 说明 |
| --- | --- |
| 版本 | DataX 202303 |
| 安装路径 | `/home/hadoop/datax`，该路径软链接到 `/home/hadoop/.versions/datax-202303` |
| 主程序 | `/home/hadoop/datax/bin/datax.py` |
| 运行用户 | `hadoop` |
| Python 环境 | 集群的 `python` 命令，Python 2.7.5 |
| 版本信息 | 运行时显示 `DataX (DATAX-OPENSOURCE-3.0)` |

DataX 由 `hadoop` 用户从命令行运行。执行前确认 Python 环境为集群的 Python 2.7.5。DataX 的 classpath 为 `$DATAX_HOME/lib/*:.`。涉及 HDFS 的作业需要在 `/home/hadoop/conf` 目录执行，使 Hadoop 配置文件位于 classpath 中。

## 目录结构

DataX 安装目录的主要内容和用途如下。

| 文件或目录 | 说明 |
| --- | --- |
| `bin/` | 启动脚本目录，主脚本为 `bin/datax.py` |
| `conf/core.json` | 核心配置，包含 JVM 参数 `-Xms1G -Xmx1G`、常用时间格式、时区 `GMT+8` 和编码 `utf-8` |
| `lib/` | DataX 依赖库 |
| `job/job.json` | 示例作业，使用 `streamreader` 向 `streamwriter` 写入 100000 条记录 |
| `plugin/reader/` | 读取插件目录 |
| `plugin/writer/` | 写入插件目录 |

插件目录包含常用的数据源插件。读取插件包括 `hdfsreader`、`streamreader`、`txtfilereader`、`mysqlreader`、`oraclereader`。写入插件包括 `hdfswriter`、`streamwriter`、`txtfilewriter`、`mysqlwriter`、`oraclewriter`。更多插件以 `plugin/reader/` 和 `plugin/writer/` 目录内容为准。

## 运行测试作业

使用示例作业验证 DataX 运行环境。以 `hadoop` 用户执行以下命令。

```bash
python /home/hadoop/datax/bin/datax.py /home/hadoop/datax/job/job.json
```

示例作业使用 `streamreader` 生成 100000 条记录并写入 `streamwriter`。执行完成后，汇总结果中 `读写失败总数: 0`，表示所有记录读写成功。

DataX 日志写入安装目录下的 `log/<YYYY-MM-DD>/`，当前路径为 `/home/hadoop/datax/log/<YYYY-MM-DD>/`。

## 命令行参数与帮助

执行以下命令查看命令行帮助。

```bash
python /home/hadoop/datax/bin/datax.py --help
```

帮助中包含 `-j/--jvm`、`--jobid`、`-m/--mode`、`-p/--params`、`-r/--reader` 和 `-w/--writer` 等参数。作业配置、运行参数和常见错误说明见[DataX 作业配置与执行](/uhadoop/developer/datax/job)。

## 与调度系统集成

DataX 可以作为调度任务中的一个命令执行。Airflow 使用 `BashOperator` 调用 DataX，DolphinScheduler 使用 Shell 任务调用 DataX。也可以在 DolphinScheduler 中配置 DataX 任务类型，但需要在 `dolphinscheduler_env.sh` 中额外设置 `DATAX_LAUNCHER` 和 `PYTHON_LAUNCHER`。集成示例和配置方法见[DataX 与调度集成](/uhadoop/developer/datax/integration)。

## 相关页面

以下页面提供 DataX 及相关组件的说明。

- 作业结构、示例配置和运行方法见[DataX 作业配置与执行](/uhadoop/developer/datax/job)。
- Airflow 和 DolphinScheduler 调度 DataX 的方法见[DataX 与调度集成](/uhadoop/developer/datax/integration)。
- Airflow 任务编排见[Airflow 服务概览](/uhadoop/developer/airflow/overview)，DolphinScheduler 工作流见[DolphinScheduler 工作流与任务](/uhadoop/developer/dolphinscheduler/workflow)。
- HDFS 文件和权限操作见[HDFS 服务概览](/uhadoop/developer/hdfs/overview)和[HDFS 命令参考](/uhadoop/developer/hdfs/commands)。
- YARN 作业查看见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)，Hive 连接见[Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)。
- 常见问题见[集群使用](/uhadoop/user/general)和[故障排查](/uhadoop/user/troubleshooting)。
