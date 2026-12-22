# Hive 开发与扩展

本文介绍 Hive 的 UDF 开发、RegexSerDe 正则解析和 HBase 外部表。示例按集群的 Hive 3.1.3 和 Hadoop 3.3.4 编写，命令以 `hadoop` 用户在 Master 或 Client 节点执行。

## 开发 UDF

UDF 使用 Java 编写，类继承 `org.apache.hadoop.hive.ql.exec.UDF`，并实现 `evaluate` 方法。以下示例实现一个将字符串转为小写的 `UDFLower`。

```java
import org.apache.hadoop.hive.ql.exec.UDF;
import org.apache.hadoop.io.Text;

public class UDFLower extends UDF {
    public Text evaluate(final Text s) {
        if (null == s) {
            return null;
        }
        return new Text(s.toString().toLowerCase());
    }
}
```

编译 UDF 需要 `hive-exec-3.1.3.jar` 和 `hadoop-common-3.3.4.jar`。在 Hive 安装节点上执行以下命令。

```bash
javac -cp "/home/hadoop/hive/lib/hive-exec-3.1.3.jar:/home/hadoop/share/hadoop/common/hadoop-common-3.3.4.jar" UDFLower.java
jar cvf UDFLower.jar UDFLower.class
```

将 jar 上传到 HDFS，并在 Hive 中加载。临时函数只在当前会话有效。

```bash
hdfs dfs -put -f UDFLower.jar /tmp/UDFLower.jar
```

```sql
ADD JAR hdfs://Ucluster/tmp/UDFLower.jar;
CREATE TEMPORARY FUNCTION my_lower AS 'UDFLower';
```

可以创建测试表验证函数。`CREATE TEMPORARY FUNCTION` 语句中的类名使用单引号。

```sql
CREATE TABLE test_hive_udf (name STRING);
INSERT INTO test_hive_udf VALUES ('HELLO WORLD HEHE');
SELECT my_lower(name) FROM test_hive_udf;
DROP TABLE test_hive_udf;
```

查询结果返回小写字符串 `hello world hehe`。

## 使用 RegexSerDe 解析日志

RegexSerDe 位于 `hive-contrib` 包中，集群文件为 `/home/hadoop/hive/lib/hive-contrib-3.1.3.jar`。使用前先加载该 jar。

```sql
ADD JAR /home/hadoop/hive/lib/hive-contrib-3.1.3.jar;
CREATE TABLE logs (
  host STRING,
  identity STRING
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.contrib.serde2.RegexSerDe'
WITH SERDEPROPERTIES (
  "input.regex" = "([^ ]*) ([^ ]*)",
  "output.format.string" = "%1$s %2$s"
)
STORED AS TEXTFILE;
```

准备测试文件并上传到 HDFS。文件每行包含两个空格分隔的字段。

```bash
printf 'host01 user01\n' > nginx_log
hdfs dfs -put -f nginx_log /tmp/nginx_log
```

加载数据并查询。

```sql
LOAD DATA INPATH '/tmp/nginx_log' INTO TABLE logs;
SELECT * FROM logs;
```

查询结果返回 `host01` 和 `user01` 两个字段。使用完成后可以执行 `DROP TABLE logs;` 删除测试表。

## 创建 HBase 外部表

Hive 可以通过 HBaseStorageHandler 创建外部表，使用 SQL 读取 HBase 中的数据。使用前需要集群已安装并开启 HBase 服务。HBase Shell 操作见[HBase 开发指南](/uhadoop/developer/hbasedev)。

先在 HBase Shell 中创建表 `t1` 并写入数据。

```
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

执行查询读取 HBase 数据。

```sql
SELECT * FROM t_hive_hbase;
```

查询结果返回 rowkey 和 `f1` 列族中的列值。

## 关于 Hive on Spark

集群支持 Hive on Spark。在 Hive 会话中执行 `SET hive.execution.engine=spark;` 后，查询使用 Spark 执行。需要通过 Spark SQL 查询 Hive 表时，使用 `spark-sql` 或 `spark-shell`，操作见[Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)。

## 相关页面

以下页面提供 Hive 的概览、连接和运维说明。

- 组件架构、端口和配置路径见[Hive 服务概览](/uhadoop/developer/hive/overview)。
- Hive CLI、Beeline 和 JDBC 连接见[Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)。
- 服务重启、参数配置和常见问题见[Hive 运维管理](/uhadoop/developer/hive/operations)。
- HBase Shell 和 HBase 开发见[HBase 开发指南](/uhadoop/developer/hbasedev)。
- Spark 访问 Hive 见[Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)。
- 常见问题汇总见 [Hive FAQ](/uhadoop/user/hive)。
