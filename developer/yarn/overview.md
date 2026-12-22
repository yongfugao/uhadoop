# YARN概述

YARN 是 UHadoop 集群的资源调度与作业运行组件，负责管理计算资源并运行应用程序。Hadoop 框架集群同时部署 HDFS 和 YARN。计算框架集群只部署 YARN，不部署 HDFS，适用于存储计算分离架构。HDFS 框架集群只部署 HDFS，不部署 YARN。集群框架的说明见[集群创建](/uhadoop/guide/instance/create)。

## 角色与运行方式

ResourceManager 运行在 Master 节点，NodeManager 运行在 Core 和 Task 节点。

- ResourceManager：部署在 master1 和 master2 上，组成高可用集群。同一时刻只有一个 ResourceManager 处于 Active 状态，另一个处于 Standby 状态。ResourceManager 通过 ZooKeeper 完成自动主备切换。
- NodeManager：运行在 Core 节点和 Task 节点上，管理本节点的资源并运行容器。Task 节点只执行计算任务，不存储 HDFS 数据。Core 节点同时存储 HDFS 数据并运行 NodeManager。
- ApplicationMaster：每个应用程序在运行时对应一个 ApplicationMaster，负责申请资源、监控和管理本应用的任务。
- Container：YARN 分配给应用程序的计算资源单元，包含内存和 vCore。任务在 Container 中运行。

当前版本 UHadoop 集群默认使用 Fair Scheduler，实际以 `yarn-site.xml` 中的 `yarn.resourcemanager.scheduler.class` 为准。调度器说明见[YARN调度器](/uhadoop/developer/yarn/scheduler)，队列在控制台管理，说明见[YARN队列管理](/uhadoop/developer/yarn/queues)。

## 服务与端口

YARN 相关服务的默认端口如下。完整端口列表见[端口配置](/uhadoop/port)。

| 服务 | 部署节点 | 默认端口 | 说明 |
| --- | --- | --- | --- |
| ResourceManager Web UI | master1、master2 | 23188 | YARN Web UI |
| ResourceManager RPC | master1、master2 | 23140 | 客户端连接 ResourceManager |
| ResourceManager Scheduler | master1、master2 | 23130 | 调度器通信地址 |
| ResourceManager Admin | master1、master2 | 23141 | 管理接口 |
| ResourceManager Resource Tracker | master1、master2 | 23125 | NodeManager 上报资源 |
| ResourceManager HTTPS Web UI | master1、master2 | 23189 | HTTPS 页面 |
| NodeManager Web UI | Core、Task 节点 | 23999 | NodeManager 页面 |
| NodeManager 地址 | Core、Task 节点 | 23333 | NodeManager 通信地址 |
| NodeManager Localizer | Core、Task 节点 | 23344 | 容器本地化服务地址 |
| MapReduce JobHistoryServer Web UI | master2（以实际集群为准） | 19888 | 作业历史页面 |
| MapReduce JobHistoryServer RPC | master2（以实际集群为准） | 10020 | `mapreduce.jobhistory.address` |

ResourceManager 高可用部署在 master1 和 master2 上，YARN 客户端会在 rm1 和 rm2 之间自动切换，不需要在提交任务时指定 Active Master 地址。MapReduce JobHistoryServer 通常部署在 master2，Web 端口为 19888，RPC 端口为 10020，实际以集群为准。高可用和服务重启见[YARN高可用特性使用指南](/uhadoop/developer/yarn/ha)。

## 提交与查看作业

在 Master 或 Client 节点上，以 `hadoop` 用户执行 YARN 命令。集群访问方式见[集群访问](/uhadoop/developer/access)，Client 节点管理见[客户端管理](/uhadoop/guide/client/index)。

MapReduce 作业使用 `hadoop jar <jar文件> <主类> [参数...]` 提交。以 `teragen` 和 `terasort` 为例。

```bash
hadoop jar /home/hadoop/hadoop-examples.jar teragen 100 /tmp/terasort_input
hadoop jar /home/hadoop/hadoop-examples.jar terasort /tmp/terasort_input /tmp/terasort_output
```

两条命令执行完成后，`teragen` 和 `terasort` 任务均以 `FINISHED SUCCEEDED` 结束。示例 jar 位于 `/home/hadoop/hadoop-examples.jar`。如果该路径下没有示例 jar，可以使用 `/home/hadoop/share/hadoop/mapreduce/` 目录中对应版本的 `hadoop-mapreduce-examples-*.jar`。作业结束后如需清理临时数据，执行 `hadoop fs -rm -skipTrash -r /tmp/terasort_input` 和 `hadoop fs -rm -skipTrash -r /tmp/terasort_output`。

常用查看和管理命令如下。

- `yarn application -list` 列出当前运行中的应用。
- `yarn application -list -appStates ALL` 列出所有状态的应用。输出包含 Application ID、名称、类型、用户、队列、状态、最终状态、进度和 Tracking URL。
- `yarn application -status <appId>` 查看指定应用的状态详情。
- `yarn application -kill <appId>` 终止指定应用。
- `yarn logs -applicationId <appId>` 查看指定应用的聚合日志。
- `yarn node -list` 列出存活的 NodeManager 和每个节点上运行的容器数。

当前集群已开启 YARN 日志聚合。应用日志汇总到 HDFS 路径 `hdfs://Ucluster/var/log/hadoop-yarn/apps/<user>/logs`，其中 `<user>` 为提交任务的用户名。MapReduce 作业的 Tracking URL 通常指向部署在 master2 的 JobHistoryServer，Web 端口为 19888，实际部署节点以集群为准。

ResourceManager Web UI 通过 master1 或 master2 的 23188 端口访问，方法见[服务WebUI接入指南](/uhadoop/developer/webui)。控制台[Yarn Application 跟踪](/uhadoop/guide/application/index)页面默认展示近 15 天数据，支持按时间查询应用和日志，仅运行结束的 MapReduce 和 Spark 应用可查看子任务日志和 Application Master 日志。

Spark、Flink 等组件也以 YARN Application 的方式运行，提交方式见各组件的开发指南。

## 相关页面

- [YARN资源配置](/uhadoop/developer/yarn/resources)介绍资源分配、规整化和参数修改。
- [YARN队列管理](/uhadoop/developer/yarn/queues)介绍队列创建、修改和删除。
- [YARN调度器](/uhadoop/developer/yarn/scheduler)介绍调度器类型和规整化因子。
- [YARN高可用特性使用指南](/uhadoop/developer/yarn/ha)介绍 ResourceManager HA 和服务重启。
- [YARN常见问题](/uhadoop/developer/yarn/faq)汇总常见问题和日志保留设置。
- [HDFS概述](/uhadoop/developer/hdfs/overview)介绍 HDFS 集群角色和端口。
- [Hadoop FAQ](/uhadoop/user/hadoop)和[集群使用](/uhadoop/user/general)提供用户侧问题汇总。
