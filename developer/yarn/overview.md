# YARN概述

YARN 是 UHadoop 集群的资源管理和作业调度组件，负责管理集群计算资源并运行应用程序。Hadoop 框架集群同时部署 HDFS 和 YARN，计算框架集群只部署 YARN。集群框架的说明见[集群创建](/uhadoop/guide/instance/create)。

## 基本概念

- ResourceManager：负责集群资源管理和调度，为应用程序分配资源。ResourceManager 部署在 master1 和 master2 上，主备切换由 ZooKeeper 完成。
- NodeManager：运行在 Core 和 Task 节点，管理节点资源并运行容器。
- ApplicationMaster：每个应用程序对应一个 ApplicationMaster，负责向 ResourceManager 申请资源并管理本应用的任务。
- Container：YARN 分配的资源单元，包含内存和 vCore 等资源。
- YARN Client：负责向 ResourceManager 提交应用程序。

UHadoop 集群默认使用 Fair Scheduler，实际以 `yarn-site.xml` 中的 `yarn.resourcemanager.scheduler.class` 为准。调度器说明见[YARN调度器](/uhadoop/developer/yarn/scheduler)，队列管理见[YARN队列管理](/uhadoop/developer/yarn/queues)。

## 访问与常用操作

ResourceManager Web UI 通过 master1 或 master2 的 23188 端口访问，完整端口配置见[端口配置](/uhadoop/port)。在 Master 或 Client 节点以 `hadoop` 用户执行 YARN 命令。

- `yarn application -list` 查看运行中的应用，`-appStates ALL` 查看所有状态的应用。
- `yarn application -status <appId>` 查看应用状态，`yarn application -kill <appId>` 终止应用。
- `yarn logs -applicationId <appId>` 查看应用日志。
- `yarn node -list` 查看 NodeManager 和节点上的容器数量。

日志聚合和 JobHistoryServer 相关说明见[YARN常见问题](/uhadoop/developer/yarn/faq)，服务重启和高可用说明见[YARN高可用特性使用指南](/uhadoop/developer/yarn/ha)。

## 相关页面

- [YARN资源配置](/uhadoop/developer/yarn/resources)介绍资源分配、规整化和参数修改。
- [YARN队列管理](/uhadoop/developer/yarn/queues)介绍队列创建、修改和删除。
- [YARN调度器](/uhadoop/developer/yarn/scheduler)介绍调度器类型和规整化因子。
- [YARN高可用特性使用指南](/uhadoop/developer/yarn/ha)介绍 ResourceManager HA 和服务重启。
- [YARN常见问题](/uhadoop/developer/yarn/faq)汇总常见问题和日志保留设置。
- [HDFS概述](/uhadoop/developer/hdfs/overview)介绍 HDFS 架构和基本概念。
- [Hadoop FAQ](/uhadoop/user/hadoop)和[集群使用](/uhadoop/user/general)提供用户侧问题汇总。
