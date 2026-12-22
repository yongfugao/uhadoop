# YARN调度器

YARN 调度器决定应用程序如何获取队列和容器资源，资源规整化规则也随调度器变化。

## 默认调度器

当前版本 UHadoop 集群默认使用 Fair Scheduler，实际以 `yarn-site.xml` 中的 `yarn.resourcemanager.scheduler.class` 为准。

## 规整化因子

FIFO 和 Capacity Scheduler 使用最小可申请资源量作为规整化因子，不可单独配置。Fair Scheduler 通过以下参数设置规整化因子，默认值分别为 1024 和 1。

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| `yarn.scheduler.increment-allocation-mb` | Fair Scheduler 内存规整化因子 | 1024 |
| `yarn.scheduler.increment-allocation-vcores` | Fair Scheduler vCore 规整化因子 | 1 |

应用程序申请的资源量不是规整化因子的整数倍时，YARN 将其调整为最小的整数倍，计算公式为 `ceil(a / b) * b`。`a` 是应用程序申请的资源量，`b` 是规整化因子。资源分配范围和示例见[YARN资源配置](/uhadoop/developer/yarn/resources)。

## 队列与调度

YARN 队列在控制台管理，入口和操作见[YARN队列管理](/uhadoop/developer/yarn/queues)。调度器参数在 `yarn-site.xml` 中配置，通过控制台**服务管理** > **参数配置**修改并重启 YARN 服务后生效，操作见[服务管理](/uhadoop/guide/service/index)。

## 相关页面

- [YARN概述](/uhadoop/developer/yarn/overview)介绍角色、端口和作业查看。
- [YARN资源配置](/uhadoop/developer/yarn/resources)介绍资源分配、规整化和参数修改。
- [YARN队列管理](/uhadoop/developer/yarn/queues)介绍队列创建、修改和删除。
- [YARN高可用特性使用指南](/uhadoop/developer/yarn/ha)介绍 ResourceManager HA 和服务重启。
- [YARN常见问题](/uhadoop/developer/yarn/faq)汇总常见问题。
- [服务管理](/uhadoop/guide/service/index)介绍控制台参数配置和重启服务。
