# YARN 运维管理

本文介绍 YARN 服务重启、ResourceManager HA 状态、NodeManager 节点、日志聚合配置和队列变更注意事项。命令以 `hadoop` 用户在 Master 或 Client 节点上执行。控制台服务管理入口见[服务管理](/uhadoop/guide/service/index)。

## 重启 YARN 服务

优先在控制台重启服务。进入集群管理，打开**服务管理**页面，选择 YARN 服务后点击重启。服务异常或参数修改后需要使配置生效时，可以通过该操作重启。详细说明见[服务管理](/uhadoop/guide/service/index)。

也可以在集群节点上使用服务脚本重启单个角色。Master 节点上的 ResourceManager 服务名为 `hadoop-yarn-resourcemanager`，Core 和 Task 节点上的 NodeManager 服务名为 `hadoop-yarn-nodemanager`。在对应节点执行 `service hadoop-yarn-resourcemanager restart` 或 `service hadoop-yarn-nodemanager restart`。

## 查看 ResourceManager HA 状态

ResourceManager 部署在 master1 和 master2 上，组成高可用集群。同一时刻只有一个节点处于 Active 状态，另一个处于 Standby 状态。YARN 客户端会在 rm1 和 rm2 之间自动切换，不需要在提交任务时写死 Active Master 地址。

可以通过 master1 或 master2 的 23188 端口 Web UI 查看当前 Active ResourceManager，也可以通过控制台集群概览查看集群信息。Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)，集群概览见[集群概览](/uhadoop/guide/instance/detail)。

## 查看 NodeManager 节点

执行 `yarn node -list` 查看存活的 NodeManager 列表和每个节点上运行的容器数。NodeManager Web UI 部署在 Core 和 Task 节点的 23999 端口。

Core 和 Task 节点的规格调整、添加、删除通过控制台节点操作完成，说明见[节点操作](/uhadoop/guide/node/operation)。如需修改单个节点上的 NodeManager 可分配资源，调整 `yarn.nodemanager.resource.memory-mb` 和 `yarn.nodemanager.resource.cpu-vcores`，参数修改方法见[YARN 资源与队列](/uhadoop/developer/yarn/resources)。

## 配置日志聚合与保留时间

当前集群已开启 YARN 日志聚合。应用日志汇总到 HDFS 路径 `hdfs://Ucluster/var/log/hadoop-yarn/apps/<user>/logs`，可以执行 `yarn logs -applicationId <appId>` 查看。

日志保留时间由以下参数控制。在控制台**服务管理** > **参数配置**中修改参数，修改后重启 Hadoop 服务生效。

| 参数 | 说明 | 建议值 |
| --- | --- | --- |
| `yarn.log-aggregation.retain-seconds` | 聚合日志保留时长，单位为秒 | 2592000，约 30 天 |
| `yarn.log-aggregation.retain-check-interval-seconds` | 检查周期，单位为秒 | 86400，约 1 天 |

`yarn.log-aggregation.retain-check-interval-seconds` 的默认值为 86400。日志保留时间过长会占用 HDFS 空间。如果 `/var/log/hadoop-yarn` 占用空间过大，可以按[集群使用](/uhadoop/user/general)中的说明查看目录占用、清理日志并调整保留参数。

## 队列变更对服务的影响

YARN 队列在控制台的[Yarn 队列管理](/uhadoop/guide/queue/index)页面创建、修改和删除。首次配置队列或删除队列时，系统会重启 YARN ResourceManager 服务。执行队列变更前确认运行中的应用状态，安排在业务低峰期操作。队列规则见[YARN 资源与队列](/uhadoop/developer/yarn/resources)。

## 相关页面

以下页面提供相关操作说明。

- 服务角色与端口见[YARN 服务概览](/uhadoop/developer/yarn/overview)。
- 资源分配、参数调整与队列管理见[YARN 资源与队列](/uhadoop/developer/yarn/resources)。
- 作业提交与日志查看见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)。
- 常见问题见 [Hadoop FAQ](/uhadoop/user/hadoop)。
