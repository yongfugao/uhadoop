# Hive 最佳实践

本文介绍 Hive 外部表访问 HBase 的方法，以及 Hive on Spark、Tez 和内存配置的实践建议。命令以 `hadoop` 用户在 Master 或 Client 节点执行。

## 创建 HBase 外部表

Hive 可以通过 HBaseStorageHandler 创建外部表，使用 SQL 读取 HBase 中的数据。使用前需要集群已安装并开启 HBase 服务。HBase Shell 操作见[HBase 开发指南](/uhadoop/developer/hbasedev)。

先在 HBase Shell 中创建表 `t1` 并写入数据。

```text
create 't1', {NAME => 'f1', VERSIONS => 2}
put 't1', 'rowkey001', 'f1:col1', 'value01'
put 't1', 'rowkey001', 'f1:col2', 'value02'
put 't1', 'rowkey001', 'f1:colf', 'value03'
scan 't1'
```

在 Hive 中创建外部表 `t_hive_hbase`，将 rowkey 映射为 `:key`，将列族 `f1` 映射为 `map<STRING,STRING>`。

```sql
CREATE EXTERNAL TABLE t_hive_hbase (
  rowkey STRING,
  cf MAP<STRING,STRING>
)
STORED BY 'org.apache.hadoop.hive.hbase.HBaseStorageHandler'
WITH SERDEPROPERTIES ("hbase.columns.mapping" = ":key,f1:")
TBLPROPERTIES ("hbase.table.name" = "t1");
```

执行 `SELECT * FROM t_hive_hbase;` 读取 HBase 数据，查询结果返回 rowkey 和 `f1` 列族中的列值。

## 执行引擎与内存

Hive 默认使用 MapReduce 引擎。集群已安装 Tez 0.10.2 并配置了 Hive on Spark，可以在会话中切换执行引擎。

```sql
-- 使用 Tez 执行引擎
SET hive.execution.engine=tez;
-- 使用 Hive on Spark 执行引擎
SET hive.execution.engine=spark;
```

执行引擎需要结合查询类型和资源使用情况选择。需要持久修改时在 `hive-site.xml` 中配置 `hive.execution.engine`。

执行 SQL 时如果日志中出现 `running beyond physical memory limits`，通过 `mapreduce.map.memory.mb` 和 `mapreduce.reduce.memory.mb` 调整 Map 或 Reduce 任务内存。参数值不要超过 YARN 可分配的资源。简单 `SELECT` 默认可能不启动 Map 任务，需要强制启动 Map 任务时设置 `hive.fetch.task.conversion=none`。参数配置方法见[Hive 高阶使用](/uhadoop/developer/hive/advanced)。

需要通过 Spark SQL 查询 Hive 表时，使用 `spark-sql` 或 `spark-shell`，见[Spark 开发指南](/uhadoop/developer/spark/develop)。

## 排查提示

- 执行 SQL 提示内存不足时，检查 `mapreduce.map.memory.mb` 和 `mapreduce.reduce.memory.mb`。
- 通过 JDBC 或 Beeline 提交任务提示文件权限不足时，使用 `hadoop` 用户连接，密码保持为空。
- Hive on Spark、执行引擎和查询慢等问题见[Hive 常见问题](/uhadoop/developer/hive/faq)。
- Hive 元数据独立管理见[元数据管理](/uhadoop/guide/instance/metadb)。

## 相关页面

- [Hive概述](/uhadoop/developer/hive/overview)介绍组件架构、端口和配置路径。
- [Hive 基础使用](/uhadoop/developer/hive/basic)介绍连接方式、SQL 操作和执行引擎切换。
- [Hive 高阶使用](/uhadoop/developer/hive/advanced)介绍服务重启、参数配置和调优。
- [Hive 开发指南](/uhadoop/developer/hive/develop)介绍 UDF 和 RegexSerDe 开发。
- [Hive 常见问题](/uhadoop/developer/hive/faq)汇总常见问题。
- [HBase 开发指南](/uhadoop/developer/hbasedev)介绍 HBase Shell 和开发操作。
- [Hive FAQ](/uhadoop/user/hive)提供用户侧问题汇总。
