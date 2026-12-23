# YARN资源配置

YARN 以内存和 vCore 为单位分配容器资源。应用程序提交时向 ResourceManager 申请资源，调度器按队列和资源规整化规则分配容器。

## 资源分配与规整化

NodeManager 管理每个节点可分配给 YARN 的资源，调度器管理单个容器可申请的资源范围。相关参数在 `yarn-site.xml` 中配置。

| 参数 | 说明 |
| --- | --- |
| `yarn.nodemanager.resource.memory-mb` | NodeManager 可分配给容器的总内存 |
| `yarn.nodemanager.resource.cpu-vcores` | NodeManager 可分配给容器的 vCore 数量 |
| `yarn.scheduler.minimum-allocation-mb` | 单个容器可申请的最小内存 |
| `yarn.scheduler.minimum-allocation-vcores` | 单个容器可申请的最小 vCore 数量 |
| `yarn.scheduler.maximum-allocation-mb` | 单个容器可申请的最大内存 |
| `yarn.scheduler.maximum-allocation-vcores` | 单个容器可申请的最大 vCore 数量 |

应用程序申请的资源量小于最小分配值时，YARN 按最小分配值分配。申请量超过最大分配值时，申请失败并抛出异常。申请量在最小值和最大值之间时，YARN 按规整化因子向上取整到最近的整数倍。

规整化因子取决于调度器。FIFO 和 Capacity Scheduler 使用最小分配值作为规整化因子，不能单独配置。Fair Scheduler 使用 `yarn.scheduler.increment-allocation-mb` 和 `yarn.scheduler.increment-allocation-vcores` 作为规整化因子，默认值分别为 1024 和 1。

规整化计算公式为 `ceil(a / b) * b`，其中 `a` 是应用程序申请的资源量，`b` 是规整化因子。例如最小分配内存为 1024 MB 时，申请 1500 MB 内存，规整化因子为 1024 时得到 2048 MB，规整化因子为 512 时得到 1536 MB。

UHadoop 集群默认使用 Fair Scheduler，实际调度器和参数值以 `yarn-site.xml` 中的配置为准。调度器说明见[YARN调度器](/uhadoop/developer/yarn/scheduler)。

## 查看节点和队列资源

YARN 命令行以 `hadoop` 用户在 Master 或 Client 节点执行。

```bash
yarn node -list -all
yarn node -status <NodeId>
yarn queue -status default
```

`yarn node -list -all` 列出所有 NodeManager。`yarn node -status <NodeId>` 输出节点的 `Memory-Capacity`、`CPU-Capacity`、`Memory-Used` 和 `CPU-Used`，`<NodeId>` 使用 `yarn node -list` 输出中的 `Node-Id`。`yarn queue -status default` 查看默认队列状态，其他队列名称以控制台 [Yarn 队列管理](/uhadoop/guide/queue/index) 页面为准。

## 资源规划建议

- 调整 `yarn.nodemanager.resource.memory-mb` 和 `yarn.nodemanager.resource.cpu-vcores` 时，不要超过节点可分配给 YARN 的物理资源，并为操作系统、DataNode 和 NodeManager 预留内存和 CPU。
- 提交作业前检查目标队列和节点剩余资源，避免单个容器申请量超过 `yarn.scheduler.maximum-allocation-mb` 或队列上限。
- 资源申请会按规整化因子向上取整，规划时按规整化后的值评估。队列资源在控制台配置，修改影响见[YARN队列管理](/uhadoop/developer/yarn/queues)。

## 修改资源参数

在控制台修改参数。进入集群管理，打开**服务管理**页面，选择服务后点击**参数配置**，再点击**修改参数**。参数配置支持新增、修改和删除参数。每个参数需要选择使用范围，范围为 `cluster`、`task`、`core` 或 `master`，并选择参数所在配置文件。修改完成后选择立即重启服务或稍后手动重启服务。参数修改需要重启服务后才生效，详细操作见[服务管理](/uhadoop/guide/service/index)。

`yarn.nodemanager.resource.memory-mb` 和 `yarn.nodemanager.resource.cpu-vcores` 可以通过控制台参数配置调整，重启 YARN 服务后生效。节点内存紧张且暂时不增加节点时，可以降低 `yarn.nodemanager.resource.memory-mb`，减少 NodeManager 分配给 YARN 的内存。相关内容见[集群使用](/uhadoop/user/general)。

## 相关页面

- [YARN概述](/uhadoop/developer/yarn/overview)介绍基本概念和常用操作。
- [YARN队列管理](/uhadoop/developer/yarn/queues)介绍队列创建、修改和删除。
- [YARN调度器](/uhadoop/developer/yarn/scheduler)介绍调度器类型和规整化因子。
- [YARN高可用特性使用指南](/uhadoop/developer/yarn/ha)介绍 ResourceManager HA 和服务重启。
- [YARN常见问题](/uhadoop/developer/yarn/faq)汇总常见问题和资源规整化示例。
- [服务管理](/uhadoop/guide/service/index)介绍控制台参数配置和重启服务。
