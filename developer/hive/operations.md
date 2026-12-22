# Hive 运维管理

本文介绍 Hive 服务重启、参数修改、日志查看和常见问题处理。控制台服务管理入口见[服务管理](/uhadoop/guide/service/index)。

## 重启 Hive 服务

优先在控制台重启 Hive 服务。进入集群管理的[服务管理](/uhadoop/guide/service/index)页面，选择 Hive 服务后执行重启。

也可以在 Master 节点使用服务脚本重启单个角色。HiveServer2 运行在 master2 上，Metastore 服务运行在 master1 上。

在 master1 上重启 Metastore。

```bash
service hive-metastore restart
```

在 master2 上重启 HiveServer2。

```bash
service hive-server2 restart
```

HiveServer2 监听 master2 的 10000 端口。重启完成后可以执行 `beeline -u 'jdbc:hive2://uhadoop-******-master2:10000/default' -e "show databases;"` 验证连接。

## 修改配置参数

Hive 配置目录为 `/home/hadoop/hive/conf`，主配置文件为 `hive-site.xml`。优先在控制台[服务管理](/uhadoop/guide/service/index)页面的参数配置中修改 `hive-site.xml` 参数，修改后重启 Hive 服务使参数生效。修改前确认参数影响范围，避免多个任务同时受影响。

`hive-site.xml` 中的 Metastore 地址指向 `thrift://uhadoop-******-master1:9083,thrift://uhadoop-******-master2:9083`。执行引擎由 `hive.execution.engine` 控制，默认值为 `mr`。集群已安装 Tez 0.10.2 并配置了 Hive on Spark，可以按需设置为 `tez` 或 `spark`。是否修改执行引擎需要结合查询类型和资源使用情况判断。

## 内存与查询参数

执行 SQL 时如果日志中出现 `running beyond physical memory limits`，可以通过以下参数增大 Map 或 Reduce 任务可用的内存。

```sql
SET mapreduce.map.memory.mb=XXX;
SET mapreduce.reduce.memory.mb=XXX;
```

将 `XXX` 替换为需要的内存值，单位为 MB。上述参数可以在会话中通过 `SET` 设置，也可以在 `/home/hadoop/hive/conf/hive-site.xml` 中配置，供后续任务默认使用。参数值需要根据集群节点规格和任务资源配额调整，不要超过 YARN 可分配的资源。

Hive 对简单 `SELECT` 默认可能不启动 Map 任务。设置 `hive.fetch.task.conversion=none` 可以强制启动 Map 任务。

```sql
SET hive.fetch.task.conversion=none;
```

该参数可以在会话中通过 `SET` 设置，也可以写入 `hive-site.xml`。

## 日志与元数据

Hive 日志位于 `/var/log/hive`。HiveServer2 的操作日志目录位于 master2 的 `/tmp/hadoop/operation_logs/`，需要检查该目录是否存在以及权限是否正常。Hive 仓库目录为 `/user/hive/warehouse`。

Hive 元数据存储在 master1 的 MySQL 数据库中。集群开启元数据独立管理后，可以在[元数据管理](/uhadoop/guide/instance/metadb)页面查看数据库状态，集群详情中可以看到关联的 UDB MySQL 资源 ID。元数据库在同一项目的集群间共享，不要直接修改数据库表结构或数据。

## 常见问题

以下问题在 Hive 使用中比较常见，详细排查步骤见 [Hive FAQ](/uhadoop/user/hive) 和 [Hue FAQ](/uhadoop/user/hue)。

- 执行 SQL 提示内存不足时，调大 `mapreduce.map.memory.mb` 和 `mapreduce.reduce.memory.mb`，或在 `hive-site.xml` 中配置后重启服务。
- 通过 JDBC 或 Beeline 提交任务提示文件权限不足时，使用 `hadoop` 用户连接，密码保持为空。
- 简单查询速度慢或需要强制启动 Map 任务时，设置 `hive.fetch.task.conversion=none`。
- 需要使用 Spark SQL 时，见[Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)。
- Hue 中执行 Hive SQL 提示 `Couldn't find log associated with operation handle` 时，检查 master2 的 `/tmp/hadoop/operation_logs/` 目录和权限，然后在 master2 执行 `service hive-server2 restart`。详情见 [Hue FAQ](/uhadoop/user/hue)。

## 相关页面

以下页面提供 Hive 的概览、连接和开发说明。

- 组件架构、端口和配置路径见[Hive 服务概览](/uhadoop/developer/hive/overview)。
- Hive CLI、Beeline 和 JDBC 连接见[Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)。
- UDF、RegexSerDe 和 HBase 外部表见[Hive 开发与扩展](/uhadoop/developer/hive/develop)。
- 常见问题汇总见 [Hive FAQ](/uhadoop/user/hive)。
- Hue 中的 Hive 使用和错误处理见[Hue 基本使用](/uhadoop/developer/hue/usage)和[Hue 用户与运维](/uhadoop/developer/hue/operations)。
- 元数据独立管理见[元数据管理](/uhadoop/guide/instance/metadb)。
- 服务管理入口见[服务管理](/uhadoop/guide/service/index)。
