# YARN 服务概览

YARN 是 UHadoop 集群的资源调度与作业运行组件，负责管理计算资源并运行应用程序。Hadoop 框架集群同时部署 HDFS 和 YARN。计算框架集群只部署 YARN，不部署 HDFS，适用于存储计算分离架构。HDFS 框架集群只部署 HDFS，不部署 YARN。集群框架的说明见[集群创建](/uhadoop/guide/instance/create)。

## 角色与运行方式

YARN 运行在 Master、Core、Task 节点上，其中 ResourceManager 在 Master 节点主备部署。

- ResourceManager：部署在 master1 和 master2 上，组成高可用集群。同一时刻只有一个 ResourceManager 处于 Active 状态，另一个处于 Standby 状态。ResourceManager 通过 ZooKeeper 完成自动主备切换。
- NodeManager：运行在 Core 节点和 Task 节点上，管理本节点的资源并运行容器。Task 节点只执行计算任务，不存储 HDFS 数据。Core 节点同时存储 HDFS 数据并运行 NodeManager。
- ApplicationMaster：每个应用程序在运行时对应一个 ApplicationMaster，负责申请资源、监控和管理本应用的任务。
- Container：YARN 分配给应用程序的计算资源单元，包含内存和 vCore。任务在 Container 中运行。

当前版本 UHadoop 集群默认使用 Fair Scheduler，实际以 `yarn-site.xml` 中的 `yarn.resourcemanager.scheduler.class` 为准。队列在控制台管理，入口见[Yarn 队列管理](/uhadoop/guide/queue/index)，队列和资源规则见[YARN 资源与队列](/uhadoop/developer/yarn/resources)。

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

ResourceManager 高可用部署在 master1 和 master2 上，YARN 客户端会在 rm1 和 rm2 之间自动切换，不需要在提交任务时指定 Active Master 地址。MapReduce JobHistoryServer 通常部署在 master2，Web 端口为 19888，`mapreduce.jobhistory.address` 通常为 `master2:10020`，实际以集群为准。

## 访问方式

在 Master 或 Client 节点上，以 `hadoop` 用户执行 `yarn application`、`yarn logs`、`yarn node` 等命令。集群访问方式见[集群访问](/uhadoop/developer/access)，Client 节点管理见[客户端管理](/uhadoop/guide/client/index)。

ResourceManager Web UI 通过 master1 或 master2 的 23188 端口访问，访问方法见[服务WebUI接入指南](/uhadoop/developer/webui)。控制台提供 Yarn Application 跟踪页面，可以按时间查询应用和日志，见[Yarn Application 跟踪](/uhadoop/guide/application/index)。

## 下一步

以下页面分别介绍资源队列、作业运行和运维管理。

- 资源分配、参数调整与队列管理见[YARN 资源与队列](/uhadoop/developer/yarn/resources)。
- 作业提交、应用查看与日志查看见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)。
- 服务重启、HA 状态、NodeManager 与日志聚合见[YARN 运维管理](/uhadoop/developer/yarn/operations)。
- 常见问题见 [Hadoop FAQ](/uhadoop/user/hadoop)。
