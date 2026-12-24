# Hive 开发指南

本文介绍 Hive 的 UDF 开发和 RegexSerDe 正则解析。命令以 `hadoop` 用户在 Master 或 Client 节点执行。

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

编译 UDF 需要 `hive-exec` 和 `hadoop-common` jar。在 Hive 安装节点上执行以下命令。

```bash
CP="$(ls /home/hadoop/hive/lib/hive-exec-*.jar | head -1):$(hadoop classpath)"
javac -cp "$CP" UDFLower.java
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

RegexSerDe 位于 `hive-contrib` 包中，jar 文件为 Hive 安装目录 `lib` 下的 `hive-contrib-*.jar`。使用前先上传到 HDFS 并加载。

```bash
hdfs dfs -put -f /home/hadoop/hive/lib/hive-contrib-*.jar /tmp/hive-contrib.jar
```

```sql
ADD JAR hdfs://Ucluster/tmp/hive-contrib.jar;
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

## 相关页面

- [Hive概述](/uhadoop/developer/hive/overview)介绍组件结构和执行引擎。
- [Hive 基础使用](/uhadoop/developer/hive/basic)介绍连接方式、SQL 操作和执行引擎切换。
- [Hive 高阶使用](/uhadoop/developer/hive/advanced)介绍服务重启、参数配置和调优。
- [Hive 最佳实践](/uhadoop/developer/hive/best-practices)介绍 HBase 外部表和引擎实践建议。
- [Hive 常见问题](/uhadoop/developer/hive/faq)汇总常见问题。
- [HBase 开发指南](/uhadoop/developer/hbasedev)介绍 HBase Shell 和开发操作。
- [Hive FAQ](/uhadoop/user/hive)提供用户侧问题汇总。
