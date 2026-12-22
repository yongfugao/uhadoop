# YARN 资源与队列

YARN 以内存和 vCore 为单位分配容器资源。应用程序提交时向 ResourceManager 申请资源，调度器按队列和资源规整化规则分配容器。本文命令以 `hadoop` 用户执行。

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

当前版本 UHadoop 集群默认使用 Fair Scheduler，实际调度器和参数值以 `yarn-site.xml` 中的 `yarn.resourcemanager.scheduler.class` 等配置为准。参数实际值优先于本文示例值。

## 修改资源参数

在控制台修改参数。进入集群管理，打开**服务管理**页面，选择服务后点击**参数配置**，再点击**修改参数**。参数配置支持新增、修改和删除参数。每个参数需要选择使用范围，范围为 `cluster`、`task`、`core` 或 `master`，并选择参数所在配置文件。修改完成后选择立即重启服务或稍后手动重启服务。参数修改需要重启服务后才生效，详细操作见[服务管理](/uhadoop/guide/service/index)。

`yarn.nodemanager.resource.memory-mb` 和 `yarn.nodemanager.resource.cpu-vcores` 可以通过控制台参数配置调整，重启 YARN 服务后生效。节点内存紧张且暂时不增加节点时，可以降低 `yarn.nodemanager.resource.memory-mb`，减少 NodeManager 分配给 YARN 的内存。相关内容见[集群使用](/uhadoop/user/general)。

## 队列管理

YARN 队列在控制台管理，入口见[Yarn 队列管理](/uhadoop/guide/queue/index)。进入**Yarn 队列管理**页面可以查看队列列表，点击**队列配置**后创建、修改或删除队列。

队列名称只能输入字母或数字，且首位必须是字母。新建队列后系统提供默认配置，可以在队列配置页面修改。首次配置队列或删除队列时，系统会重启 YARN ResourceManager 服务，请在业务低峰期操作。

调度器决定队列的资源分配方式。当前版本默认使用 Fair Scheduler，实际配置以 `yarn-site.xml` 为准。

## 相关页面

以下页面提供相关操作说明。

- 作业提交和应用查看见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)。
- 服务重启、HA 状态和日志聚合见[YARN 运维管理](/uhadoop/developer/yarn/operations)。
- 常见问题见 [Hadoop FAQ](/uhadoop/user/hadoop)。
- 节点内存告警和日志清理见[集群使用](/uhadoop/user/general)。
