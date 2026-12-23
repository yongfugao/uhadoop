# YARN常见问题

本文汇总 YARN 的常见问题。更多用户侧问题见 [Hadoop FAQ](/uhadoop/user/hadoop) 和[集群使用](/uhadoop/user/general)。

## 如何调整 Task 节点配置

Task 节点必须保持统一配置。需要调整 Task 节点配置时，只能删除现有的 Task 节点后重新选择新的类型。

删除 Task 节点会影响正在运行的任务，删除前需要自行备份节点上的数据。

## 申请 1000 MB 内存为什么分配了更多内存

YARN 内置资源规整化算法，规定了最小可申请资源量、最大可申请资源量和规整化因子。申请量小于最小可申请资源量时，YARN 按最小可申请量分配。申请量大于最大可申请资源量时，申请失败并抛出异常。申请量在两者之间时，YARN 按规整化因子向上规整，公式为 `ceil(a / b) * b`。`a` 是应用程序申请的资源，`b` 是规整化因子。

`yarn-site.xml` 中的相关参数如下，实际值以集群配置为准。

| 参数 | 说明 |
| --- | --- |
| `yarn.scheduler.minimum-allocation-mb` | 最小可申请内存量 |
| `yarn.scheduler.minimum-allocation-vcores` | 最小可申请 CPU 数 |
| `yarn.scheduler.maximum-allocation-mb` | 最大可申请内存量 |
| `yarn.scheduler.maximum-allocation-vcores` | 最大可申请 CPU 数 |

FIFO 和 Capacity Scheduler 的规整化因子等于最小可申请资源量，不能单独配置。Fair Scheduler 的规整化因子由 `yarn.scheduler.increment-allocation-mb` 和 `yarn.scheduler.increment-allocation-vcores` 设置，默认值分别为 1024 和 1。

例如最小可申请内存量为 1024 MB 时，申请 1500 MB 内存会得到 2048 MB。规整化因子为 512 时，申请 1500 MB 内存会得到 1536 MB。参数说明见[YARN资源配置](/uhadoop/developer/yarn/resources)和[YARN调度器](/uhadoop/developer/yarn/scheduler)。

## 如何在任务日志中定位损坏的文件

压缩文件损坏会导致任务失败。可以通过任务日志定位损坏文件。

1. 在 YARN Web UI 找到出错的任务。
2. 点击查看任务详情，打开任务的 History 链接。
3. 找到失败的 Mapper，查看该 Mapper 处理的是哪个文件。

如果该文件对结果影响不大，可以在提交任务时指定 `mapreduce.map.skip.maxrecords` 跳过错误记录。也可以改用 lzo 压缩格式。gzip 压缩需要保持整个文件完整才能解压，lzo 在文件部分损坏时仍可让任务继续运行。

## 客户端提交任务提示 UnknownHostException

集群节点间默认使用 Hostname 通信。将 master1 的 `/etc/hosts` 中关于 UHadoop 节点的记录复制到其他节点本地的 `/etc/hosts` 中。

## 任务日志在哪里查看

- 在浏览器访问绑定在 master1 或 master2 外网 IP 的 23188 端口查看任务详情，需要开放外网防火墙的 23188 端口。
- 通过 Hue 页面查看任务详情。
- 任务日志默认存储在 HDFS 的 `/var/log/hadoop-yarn/apps/<submituser>/logs`，`<submituser>` 为提交任务的用户名。可以通过 Web 方式查看 HDFS 文件，或使用 HDFS 命令下载日志到本地。

## 日志聚合保留时间如何调整

当前集群已开启 YARN 日志聚合。日志保留时间由以下参数控制，在控制台**服务管理** > **参数配置**中修改，修改后重启 Hadoop 服务生效。

| 参数 | 说明 | 建议值 |
| --- | --- | --- |
| `yarn.log-aggregation.retain-seconds` | 聚合日志保留时长，单位为秒 | 2592000，约 30 天 |
| `yarn.log-aggregation.retain-check-interval-seconds` | 检查周期，单位为秒 | 86400，约 1 天 |

日志保留时间过长会占用 HDFS 空间。如果 `/var/log/hadoop-yarn` 占用空间过大，可以按[集群使用](/uhadoop/user/general)中的说明查看目录占用、清理日志并调整保留参数。

## 应用长时间处于 ACCEPTED 状态

ACCEPTED 表示应用在等待资源。执行 `yarn application -list -appStates ALL` 查看应用状态，执行 `yarn node -list` 查看 NodeManager，执行 `yarn queue -status <队列名>` 查看队列状态，队列名称以控制台为准。重点检查以下项目。

- 目标队列的资源和最大容量是否已占满，或应用提交到了资源不足的队列。
- 所有 NodeManager 是否均为 RUNNING，节点的可用内存和 vCore 是否足够。
- 单个容器申请量是否超过 `yarn.scheduler.maximum-allocation-mb` 或队列上限。
- 申请资源是否经过规整化后被放大，例如申请 1500 MB 内存实际需要 2048 MB。

资源不足时等待运行中的任务释放资源，或降低单个容器的资源申请量。需要调整队列资源时在控制台队列管理页面操作，修改影响见[YARN队列管理](/uhadoop/developer/yarn/queues)。

## 任务容器因内存超限被终止

YARN 日志中出现 `running beyond physical memory limits` 时，表示容器实际内存超过申请值。可以按任务类型调整。

- MapReduce 或 Hive 任务：提高 `mapreduce.map.memory.mb`、`mapreduce.reduce.memory.mb` 及对应的 Java 堆内存，配置示例见[Hive 常见问题](/uhadoop/developer/hive/faq)。
- Spark 任务：提高 `--executor-memory`，必要时增加 `spark.executor.memoryOverhead`，同时检查数据倾斜和并行度，见[Spark 常见问题](/uhadoop/developer/spark/faq)。
- 调整后确认容器实际申请值和节点可用资源，避免申请量超过节点或队列上限。

## 相关页面

- [YARN概述](/uhadoop/developer/yarn/overview)介绍基本概念和常用操作。
- [YARN资源配置](/uhadoop/developer/yarn/resources)介绍资源分配、规整化和参数修改。
- [YARN队列管理](/uhadoop/developer/yarn/queues)介绍队列创建、修改和删除。
- [YARN调度器](/uhadoop/developer/yarn/scheduler)介绍调度器类型和规整化因子。
- [YARN高可用特性使用指南](/uhadoop/developer/yarn/ha)介绍 ResourceManager HA 和服务重启。
- [Hadoop FAQ](/uhadoop/user/hadoop)和[集群使用](/uhadoop/user/general)提供用户侧问题汇总。
