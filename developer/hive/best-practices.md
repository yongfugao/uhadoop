# Hive 最佳实践

本文介绍 Hive 外部表访问 HBase 的方法，表设计与存储格式、执行引擎和内存配置的实践建议，以及在 Hive 中查询 Hudi、Paimon 和 Iceberg 表的方式。命令以 `hadoop` 用户在 Master 或 Client 节点执行。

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

Hive 默认使用 MapReduce 引擎。Tez 为可选组件，创建集群时可按需安装；集群安装 Tez 并支持 Hive on Spark 时，可以在会话中切换执行引擎。

```sql
-- 使用 Tez 执行引擎
SET hive.execution.engine=tez;
-- 使用 Hive on Spark 执行引擎
SET hive.execution.engine=spark;
```

执行引擎需要结合查询类型和资源使用情况选择。需要持久修改时在 `hive-site.xml` 中配置 `hive.execution.engine`。

执行 SQL 时如果日志中出现 `running beyond physical memory limits`，通过 `mapreduce.map.memory.mb` 和 `mapreduce.reduce.memory.mb` 调整 Map 或 Reduce 任务内存。参数值不要超过 YARN 可分配的资源。简单 `SELECT` 默认可能不启动 Map 任务，需要强制启动 Map 任务时设置 `hive.fetch.task.conversion=none`。参数配置方法见[Hive 高阶使用](/uhadoop/developer/hive/advanced)。

需要通过 Spark SQL 查询 Hive 表时，使用 `spark-sql` 或 `spark-shell`，见[Spark 开发指南](/uhadoop/developer/spark/develop)。

## 表设计与存储格式

- 创建表时明确列类型和分区字段，按查询过滤条件设计分区，例如按日期 `dt` 分区；避免分区字段过多导致产生大量小目录和小文件。
- 除特殊场景外优先使用 ORC 或 Parquet 列式存储，查询时只选择需要的列并携带分区过滤条件，避免 `SELECT *` 扫描全部列。
- 需要按字段关联或去重的场景可以评估分桶，分桶数量结合数据量设置，避免分桶过多。
- 写入后可以使用 `SHOW PARTITIONS <表名>` 查看分区，使用 `DESCRIBE FORMATTED <表名>` 查看存储格式、位置和表属性。
- 大量小文件会影响查询性能，可以按[Hive 高阶使用](/uhadoop/developer/hive/advanced)中的合并小文件参数合并，或在写入前控制文件大小。

以下为按日期分区的 ORC 表示例。

```sql
CREATE TABLE events_orc (
  id BIGINT,
  name STRING
)
PARTITIONED BY (dt STRING)
STORED AS ORC;
```

## 数据湖表查询

Hive 可以查询 Hudi、Paimon 和 Iceberg 表。集群安装对应组件后，连接器 jar 位于 `/home/hadoop/hive/lib/`，并需要加入 `hive-site.xml` 的 `hive.aux.jars.path`；Iceberg 还需要设置 `iceberg.engine.hive.enabled=true`。安装组件或修改 Hive 配置后重启 Hive 服务，确保 HiveServer2 和 Hue 也能加载连接器。

查询数据湖表时注意以下事项。

- Hive 适合对数据湖表做只读分析。写入、更新和删除优先在 Spark 或 Flink 中执行，避免多个引擎同时写同一张表。
- 查询时只选择需要的列，并携带分区过滤条件，避免使用 `SELECT *` 扫描全表。
- 通过 Beeline 或 Hue 查询提示找不到 `StorageHandler`、`InputFormat` 等类时，确认对应的连接器 jar 已加入 `hive.aux.jars.path` 并重启 Hive 服务；临时也可以在 Hive 会话中执行 `ADD JAR` 加载。

### Hudi 表

Hudi 表通过 Spark 或 Flink 写入。通过 Spark SQL 创建 Hudi 表时需要启用 Hudi Spark 扩展 `org.apache.spark.sql.hudi.HoodieSparkSessionExtension`，配置 `spark.serializer=org.apache.spark.serializer.KryoSerializer`，并使用 Hive Metastore 作为 Catalog；创建或通过 Hudi Hive Sync 同步后，Hive 可以直接查询该表。

```sql
SELECT id, name, dt
FROM hudi_table
WHERE dt = '2026-12-23';
```

- Hive 使用 `hudi-hadoop-mr-bundle` 读取 Hudi 表，Hive 侧不执行 `UPDATE` 或 `DELETE`，数据变更在 Spark 或 Flink 中完成并同步到 Hive Metastore。
- Hudi 表包含 `_hoodie_commit_time`、`_hoodie_commit_seqno`、`_hoodie_record_key`、`_hoodie_partition_path` 和 `_hoodie_file_name` 等元数据列，建议显式选择业务列，避免 `SELECT *` 返回这些列。
- COW 表可以直接在 Hive 中查询。MOR 表在 Hive 中读取基础文件，未合并日志中的最新数据需要通过 Spark 或 Flink 查询，或等待 compaction 合并。
- 表结构或分区变化后，确认 Hudi 已通过 Hive Sync 更新 Hive 元数据，避免 Hive 读取旧分区或旧表结构。

### Paimon 表

Paimon 表通过 Spark 或 Flink 写入。使用 Spark 操作 Paimon 表时，配置 `spark.sql.extensions=org.apache.paimon.spark.extensions.PaimonSparkSessionExtensions`；创建 Paimon Catalog 时将 `metastore` 配置为 `hive` 并填写 Hive Metastore 地址。表创建后会注册到 Hive Metastore，Hive 使用 `paimon-hive-connector` 直接查询。

```sql
SELECT id, name, dt
FROM paimon_table
WHERE dt = '2026-12-23';
```

- Hive 侧以查询分析为主。写入、更新、删除、修改表结构和 compaction 在 Spark 或 Flink 的 Paimon Catalog 中执行。
- 查询时按分区字段过滤，减少读取的分区和文件数量。主键表的数据更新由 Paimon 在写入端完成，Hive 查询到的是当前表的快照数据。

### Iceberg 表

Hive 查询 Iceberg 表需要 `iceberg-hive-runtime` jar，并设置 `iceberg.engine.hive.enabled=true`。安装 Iceberg 组件后，jar 位于 `/home/hadoop/iceberg/`，并由安装流程加入 Hive 的 `hive.aux.jars.path`。

在 Hive 中创建和查询 Iceberg 表的示例如下。

```sql
CREATE TABLE iceberg_table (
  id INT,
  name STRING
)
PARTITIONED BY (dt STRING)
STORED BY 'org.apache.iceberg.mr.hive.HiveIcebergStorageHandler';

INSERT INTO iceberg_table VALUES (1, 'a', '2026-12-23');

SELECT id, name, dt
FROM iceberg_table
WHERE dt = '2026-12-23';
```

- Hive 创建的 Iceberg 表使用 Hive Metastore 作为 Catalog。数据更新、分区管理和表结构变更优先在 Spark 或 Flink 中执行。
- 如果集群尚未在 Hive 配置中启用 Iceberg，可以在 Hive 会话中执行 `ADD JAR` 加载 `/home/hadoop/iceberg/` 下的 `iceberg-hive-runtime` jar，并执行 `SET iceberg.engine.hive.enabled=true;`。配置写入 `hive-site.xml` 并重启 Hive 服务后不需要每次手动加载。
- 如果表在 Spark 或 Flink 中已按分区字段分区，查询时使用分区列过滤，减少扫描的数据文件。

## 排查提示

- 执行 SQL 提示内存不足时，检查 `mapreduce.map.memory.mb` 和 `mapreduce.reduce.memory.mb`。
- 通过 JDBC 或 Beeline 提交任务提示文件权限不足时，使用 `hadoop` 用户连接，密码保持为空。
- Hive on Spark、执行引擎和查询慢等问题见[Hive 常见问题](/uhadoop/developer/hive/faq)。
- Hive 查询 Hudi、Paimon 或 Iceberg 表提示找不到 `StorageHandler` 或 `InputFormat` 时，检查对应连接器 jar 是否已加入 `hive.aux.jars.path`，修改配置后重启 Hive 服务。
- Hive 元数据独立管理见[元数据管理](/uhadoop/guide/instance/metadb)。

## 相关页面

- [Hive概述](/uhadoop/developer/hive/overview)介绍组件结构和执行引擎。
- [Hive 基础使用](/uhadoop/developer/hive/basic)介绍连接方式、SQL 操作和执行引擎切换。
- [Hive 高阶使用](/uhadoop/developer/hive/advanced)介绍服务重启、参数配置和调优。
- [Hive 开发指南](/uhadoop/developer/hive/develop)介绍 UDF 和 RegexSerDe 开发。
- [Hive 常见问题](/uhadoop/developer/hive/faq)汇总常见问题。
- [HBase 开发指南](/uhadoop/developer/hbasedev)介绍 HBase Shell 和开发操作。
- [Hive FAQ](/uhadoop/user/hive)提供用户侧问题汇总。
