# DolphinScheduler 集成示例

本文介绍在 DolphinScheduler 中通过 Shell 任务调用 DataX 和提交 Spark 作业的示例。

## Shell 任务调用 DataX

在 Shell 任务的脚本中写入以下命令。

```bash
cd /home/hadoop/conf && python /home/hadoop/datax/bin/datax.py /path/to/job.json
```

将 `/path/to/job.json` 替换为 DataX 作业文件的实际路径。进入 `/home/hadoop/conf` 后，Hadoop 配置文件位于 DataX 的 classpath 中，DataX 可以解析 `hdfs://Ucluster`。任务执行用户需要能读取作业 JSON 和 Hadoop 配置文件。

DataX 作业配置见[DataX 基础使用](/uhadoop/developer/datax/basic)，写入 HDFS 和运行参数见[DataX 高阶使用](/uhadoop/developer/datax/advanced)，调度集成见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)。

## Shell 任务提交 Spark 作业

在 Shell 任务中可以直接提交 Spark 作业。以下示例提交 Python 应用。

```bash
/home/hadoop/spark/bin/spark-submit --master yarn --deploy-mode client /path/to/app.py
```

提交前确认应用文件和依赖在 Worker 节点可访问，并检查 YARN 资源是否充足。Spark 作业的运行状态可以在 YARN 中查看，见[YARN概述](/uhadoop/developer/yarn/overview)。Spark 作业说明见[Spark 基础使用](/uhadoop/developer/spark/basic)。

## 相关页面

- [DolphinScheduler概述](/uhadoop/developer/dolphinscheduler/overview)介绍部署拓扑和访问方式。
- [DolphinScheduler 快速开始](/uhadoop/developer/dolphinscheduler/quick-start)介绍项目、工作流和任务配置。
- [DolphinScheduler 配置指引](/uhadoop/developer/dolphinscheduler/configuration-guide)介绍安装路径、配置文件和运维配置。
- [DataX 基础使用](/uhadoop/developer/datax/basic)和[DataX 高阶使用](/uhadoop/developer/datax/advanced)介绍 DataX 作业配置。
- [Spark 基础使用](/uhadoop/developer/spark/basic)介绍 Spark 作业提交。
- [DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)汇总常见故障处理。
