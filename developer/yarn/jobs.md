# YARN 作业运行与查看

本文介绍在 UHadoop 集群提交 MapReduce 作业，以及通过命令行、控制台和 Web UI 查看 YARN 应用。命令以 `hadoop` 用户在 Master 或 Client 节点上执行。

## 提交作业

MapReduce 作业使用 `hadoop jar` 提交，命令格式为 `hadoop jar <jar文件> <主类> [参数...]`。以 `teragen` 和 `terasort` 为例。

```bash
hadoop jar /home/hadoop/hadoop-examples.jar teragen 100 /tmp/terasort_input
hadoop jar /home/hadoop/hadoop-examples.jar terasort /tmp/terasort_input /tmp/terasort_output
```

两条命令执行完成后，`teragen` 和 `terasort` 任务均以 `FINISHED SUCCEEDED` 结束。示例 jar 位于 `/home/hadoop/hadoop-examples.jar`。如果该路径下没有示例 jar，可以使用 `/home/hadoop/share/hadoop/mapreduce/` 目录中对应版本的 `hadoop-mapreduce-examples-*.jar`。

作业结束后如需清理临时数据，执行以下命令。

```bash
hadoop fs -rm -skipTrash -r /tmp/terasort_input
hadoop fs -rm -skipTrash -r /tmp/terasort_output
```

Spark、Flink 等组件也以 YARN Application 的方式运行，提交方式见各组件的开发指南。

## 查看应用列表与状态

YARN 提供以下命令查看和管理应用。

- `yarn application -list` 列出当前运行中的应用。
- `yarn application -list -appStates ALL` 列出所有状态的应用。输出包含 Application ID、名称、类型、用户、队列、状态、最终状态、进度和 Tracking URL。
- `yarn application -status <appId>` 查看指定应用的状态详情。
- `yarn application -kill <appId>` 终止指定应用。
- `yarn logs -applicationId <appId>` 查看指定应用的聚合日志。
- `yarn node -list` 列出存活的 NodeManager 和每个节点上运行的容器数。

## 查看应用日志与详情

当前集群已开启 YARN 日志聚合。应用日志汇总到 HDFS 路径 `hdfs://Ucluster/var/log/hadoop-yarn/apps/<user>/logs`，其中 `<user>` 为提交任务的用户名。可以执行 `yarn logs -applicationId <appId>` 查看日志，也可以使用 HDFS 命令查看该目录下的日志文件。

`yarn application -list -appStates ALL` 的输出中包含 Tracking URL。MapReduce 作业的 Tracking URL 通常指向部署在 master2 的 JobHistoryServer，Web 端口为 19888，实际部署节点以集群为准。

控制台提供 Yarn Application 跟踪页面，见[Yarn Application 跟踪](/uhadoop/guide/application/index)。页面默认展示近 15 天数据，可以设置时间范围查询应用。对于 MapReduce 和 Spark 类型的 Application，可以查看子任务日志和 Application Master 日志。只有运行结束的任务才能查询到日志，其他类型的 Application 不支持查看详情。

ResourceManager Web UI 部署在 master1 和 master2 的 23188 端口，访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。任务失败排查和日志清理见[集群使用](/uhadoop/user/general)和 [Hadoop FAQ](/uhadoop/user/hadoop)。

## 相关页面

以下页面提供相关操作说明。

- 资源分配与队列管理见[YARN 资源与队列](/uhadoop/developer/yarn/resources)。
- 服务重启、HA 状态和日志保留参数见[YARN 运维管理](/uhadoop/developer/yarn/operations)。
- 常见问题见 [Hadoop FAQ](/uhadoop/user/hadoop)。
