# Hive 高阶使用

本文介绍 Hive 作业调优、HiveServer2、服务重启、参数配置、日志和元数据。控制台服务管理入口见[服务管理](/uhadoop/guide/service/index)。

## Hive 作业调优

### 代码优化

- 先过滤数据再执行 JOIN，读取表时进行分区过滤，避免全表扫描。
- 重复使用的数据可以写入中间表，减少重复计算。
- 存在多个 `COUNT(DISTINCT ...)` 时，可以使用两层 `GROUP BY` 减少数据膨胀。
- 数据倾斜时可以使用 `hive.map.aggr=true`、`hive.groupby.mapaggr.checkinterval=200000` 和 `hive.groupby.skewindata=true`，对热点 Join Key 可以做随机化处理。

### 内存和 CPU 参数

Map 或 Reduce 任务内存不足时，可以调整以下参数。参数值需要根据集群节点规格和 YARN 可分配资源设置。

```sql
SET mapreduce.map.memory.mb=2304;
SET mapreduce.map.java.opts=-Xmx2048m;
SET mapreduce.reduce.memory.mb=2304;
SET mapreduce.reduce.java.opts=-Xmx2048m;
```

需要调整任务 CPU 核数时，可以设置 `mapreduce.map.cpu.vcores` 和 `mapreduce.reduce.cpu.vcores`。公平调度器下该设置可能不生效。

### Fetch task 和并行运行

Hive 对简单 `SELECT` 默认可能不启动 Map 任务，设置 `hive.fetch.task.conversion=none` 可以强制启动 Map 任务。

```sql
SET hive.fetch.task.conversion=none;
```

需要并行执行互不依赖的阶段时，开启并行运行。

```sql
SET hive.exec.parallel=true;
SET hive.exec.parallel.thread.number=8;
```

### 开启向量化

向量化执行默认关闭，可以按需开启。

```sql
SET hive.vectorized.execution.enabled=true;
SET hive.vectorized.execution.reduce.enabled=true;
```

### Task 数量优化

Map Task 数量受 `mapred.map.tasks`、`mapred.min.split.size` 和 `dfs.block.size` 控制。小文件较多时可以适当减少 Map Task；单个文件较大时可以降低 `mapred.min.split.size` 或增加 `mapred.map.tasks`。

Reduce Task 数量由 `hive.exec.reducers.bytes.per.reducer`、`hive.exec.reducers.max` 和 `mapred.reduce.tasks` 控制。Reduce 数量过多会增加启动开销并可能产生大量小文件。

### 合并小文件

可以使用以下参数合并小文件。

```sql
SET hive.merge.mapfiles=true;
SET hive.merge.mapredfiles=true;
SET hive.merge.size.per.task=256000000;
```

以上参数可以在会话中通过 `SET` 设置，也可以在 `/home/hadoop/hive/conf/hive-site.xml` 中配置。

## HiveServer2 负载均衡

当前集群默认在 master2 部署 HiveServer2，端口为 10000，Hive 客户端、Beeline、JDBC 和 Hue 连接 `master2:10000`。当前配置未启用 HiveServer2 的 ZooKeeper 服务发现，直接使用 master2 地址连接。

如果部署多个 HiveServer2 实例，可以保持各实例使用相同的 Hive Metastore 配置，并在客户端和 Hue 前配置代理或负载均衡提供统一连接地址。连接方式见[Hive 基础使用](/uhadoop/developer/hive/basic)。

## 重启 Hive 服务

优先在控制台重启 Hive 服务。进入集群管理的[服务管理](/uhadoop/guide/service/index)页面，选择 Hive 服务后执行重启。

也可以在 Master 节点使用服务脚本重启单个角色。Metastore 服务运行在 master1 上，HiveServer2 运行在 master2 上。

```bash
# master1
service hive-metastore restart
# master2
service hive-server2 restart
```

HiveServer2 监听 master2 的 10000 端口。重启完成后可以执行 `beeline -u 'jdbc:hive2://uhadoop-******-master2:10000/default' -e "show databases;"` 验证连接。

## 修改配置参数

Hive 配置目录为 `/home/hadoop/hive/conf`，主配置文件为 `hive-site.xml`。优先在控制台[服务管理](/uhadoop/guide/service/index)页面的参数配置中修改 `hive-site.xml` 参数，修改后重启 Hive 服务使参数生效。

`hive-site.xml` 中的 Metastore 地址指向 `thrift://uhadoop-******-master1:9083,thrift://uhadoop-******-master2:9083`。执行引擎由 `hive.execution.engine` 控制，默认值为 `mr`，可以设置为 `tez` 或 `spark`。

## 日志与元数据

Hive 日志位于 `/var/log/hive`。HiveServer2 的操作日志目录位于 master2 的 `/tmp/hadoop/operation_logs/`，需要检查该目录是否存在以及权限是否正常。Hive 仓库目录为 `/user/hive/warehouse`。

Hive 元数据存储在 master1 的 MySQL 数据库中。集群开启元数据独立管理后，可以在[元数据管理](/uhadoop/guide/instance/metadb)页面查看数据库状态。不要直接修改数据库表结构或数据。

## 相关页面

- [Hive概述](/uhadoop/developer/hive/overview)介绍组件结构和执行引擎。
- [Hive 基础使用](/uhadoop/developer/hive/basic)介绍连接方式、SQL 操作和执行引擎切换。
- [Hive 开发指南](/uhadoop/developer/hive/develop)介绍 UDF 和 RegexSerDe 开发。
- [Hive 最佳实践](/uhadoop/developer/hive/best-practices)介绍 HBase 外部表和引擎实践建议。
- [Hive 常见问题](/uhadoop/developer/hive/faq)汇总常见问题。
- [元数据管理](/uhadoop/guide/instance/metadb)和[服务管理](/uhadoop/guide/service/index)提供控制台操作入口。
