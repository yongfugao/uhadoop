# YARN高可用特性使用指南

本文介绍 YARN ResourceManager 的高可用配置、客户端自动切换、服务重启和 NodeManager 查看方法。YARN 命令以 `hadoop` 用户在 Master 或 Client 节点执行。

## ResourceManager HA

ResourceManager 部署在 master1 和 master2 上，组成高可用集群。同一时刻只有一个 ResourceManager 处于 Active 状态，另一个处于 Standby 状态。ResourceManager 通过 ZooKeeper 完成自动主备切换。

可以通过 master1 或 master2 的 23188 端口 Web UI 查看当前 Active ResourceManager，访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

## 客户端自动切换

YARN 客户端会在 rm1 和 rm2 之间自动切换，不需要在提交任务时写死 Active Master 地址。客户端提交作业的方式见[YARN概述](/uhadoop/developer/yarn/overview)。

## 重启 YARN 服务

优先在控制台重启服务。进入集群管理，打开**服务管理**页面，选择 YARN 服务后点击重启。服务异常或参数修改后需要使配置生效时，可以通过该操作重启，见[服务管理](/uhadoop/guide/service/index)。

也可以在集群节点上使用服务脚本重启单个角色。Master 节点上的 ResourceManager 服务名为 `hadoop-yarn-resourcemanager`，Core 和 Task 节点上的 NodeManager 服务名为 `hadoop-yarn-nodemanager`。在对应节点以 root 用户执行以下命令。

```bash
service hadoop-yarn-resourcemanager restart
service hadoop-yarn-nodemanager restart
```

## 查看 NodeManager

执行 `yarn node -list` 查看存活的 NodeManager 列表和每个节点上运行的容器数。NodeManager Web UI 部署在 Core 和 Task 节点的 23999 端口。

Core 和 Task 节点的规格调整、添加、删除通过控制台节点操作完成，说明见[节点操作](/uhadoop/guide/node/operation)。如需修改单个节点上的 NodeManager 可分配资源，调整 `yarn.nodemanager.resource.memory-mb` 和 `yarn.nodemanager.resource.cpu-vcores`，参数修改方法见[YARN资源配置](/uhadoop/developer/yarn/resources)。

## 相关页面

- [YARN概述](/uhadoop/developer/yarn/overview)介绍角色、端口和作业查看。
- [YARN资源配置](/uhadoop/developer/yarn/resources)介绍资源分配、规整化和参数修改。
- [YARN队列管理](/uhadoop/developer/yarn/queues)介绍队列创建、修改和删除。
- [YARN调度器](/uhadoop/developer/yarn/scheduler)介绍调度器类型和规整化因子。
- [YARN常见问题](/uhadoop/developer/yarn/faq)汇总常见问题。
- [服务管理](/uhadoop/guide/service/index)和[节点操作](/uhadoop/guide/node/operation)提供控制台操作入口。
