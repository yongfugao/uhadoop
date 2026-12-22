# Hive 基础使用

本文介绍在 UHadoop 集群使用 Hive CLI、Beeline、JDBC 和 Hue 访问 Hive 并执行 SQL。命令以 `hadoop` 用户在 Master 或 Client 节点执行。文中 `uhadoop-******-master2` 表示 master2 节点主机名，`******` 为实际集群标识。

## Hive CLI

在 Master 或 Client 节点执行 `hive --version` 查看版本，当前集群返回 Hive 3.1.3。执行 `hive` 进入交互式命令行。`hive -e "show databases;"` 直接执行 SQL，`hive -f <sql文件>` 执行文件中的 SQL。

以下 SQL 演示创建测试表、写入数据、查询、统计和删除测试表的流程。测试表名为 `test_hive`，执行完成后会被删除。

```sql
CREATE TABLE test_hive (id INT, name STRING);
INSERT INTO test_hive VALUES (1, 'test_ucloud'), (2, 'test_hive');
SELECT * FROM test_hive;
SELECT COUNT(*) FROM test_hive;
DROP TABLE test_hive;
```

## Beeline

HiveServer2 部署在 master2 的 10000 端口。执行以下命令连接默认数据库 `default`。

```bash
beeline -u 'jdbc:hive2://uhadoop-******-master2:10000/default'
```

用户名和密码可以为空。连接后可以执行 `show databases;`、建表、插入、查询和删除表等 SQL。也可以在交互式 `beeline` 会话中执行 `!connect jdbc:hive2://uhadoop-******-master2:10000/default;` 连接。

执行单条 SQL 时使用 `-e` 参数。

```bash
beeline -u 'jdbc:hive2://uhadoop-******-master2:10000/default' -e "show databases;"
```

Python 程序可以使用 `pyhive` 等支持 HiveServer2 协议的客户端库连接 `uhadoop-******-master2:10000`，数据库为 `default`。依赖安装根据实际 Python 环境处理。

## JDBC 连接

Java 程序使用 `org.apache.hive.jdbc.HiveDriver` 连接 HiveServer2，地址为 `jdbc:hive2://uhadoop-******-master2:10000/default`，用户名和密码可以为空。以下示例创建测试表 `test_hive`，写入数据，查询结果并删除测试表。

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

public class HiveJdbcClient {
    public static void main(String[] args) throws Exception {
        Class.forName("org.apache.hive.jdbc.HiveDriver");
        Connection con = DriverManager.getConnection(
                "jdbc:hive2://uhadoop-******-master2:10000/default", "", "");
        Statement stmt = con.createStatement();
        stmt.execute("DROP TABLE IF EXISTS test_hive");
        stmt.execute("CREATE TABLE test_hive (id INT, name STRING)");
        stmt.execute("INSERT INTO test_hive VALUES (1, 'test_ucloud'), (2, 'test_hive')");
        ResultSet res = stmt.executeQuery("SELECT id, name FROM test_hive");
        while (res.next()) {
            System.out.println(res.getInt(1) + "\t" + res.getString(2));
        }
        stmt.execute("DROP TABLE test_hive");
        stmt.close();
        con.close();
    }
}
```

Hive 的 JDBC 驱动和 Hadoop 依赖位于集群的安装目录。编译和运行示例可以使用以下命令。

```bash
CP=".:/home/hadoop/hive/conf:/home/hadoop/hive/lib/*:/home/hadoop/share/hadoop/common/*:/home/hadoop/share/hadoop/common/lib/*"
javac -cp "$CP" HiveJdbcClient.java
java -cp "$CP" HiveJdbcClient
```

通过 JDBC 或 Beeline 提交任务时提示文件权限不足，使用 `hadoop` 用户连接，密码保持为空。相关说明见[Hive 常见问题](/uhadoop/developer/hive/faq)。

## 切换执行引擎

Hive 默认使用 MapReduce 引擎。集群已安装 Tez 0.10.2，可以在 Hive CLI 或 Beeline 会话中切换执行引擎。

```sql
SET hive.execution.engine=tez;
```

切回 MapReduce 引擎执行 `SET hive.execution.engine=mr;`。集群同时支持使用 Spark 作为 Hive 执行引擎，在会话中执行 `SET hive.execution.engine=spark;` 后，查询通过 Hive on Spark 执行。

该设置只对当前会话生效。需要持久修改时，在 `hive-site.xml` 中设置 `hive.execution.engine`，修改方法见[Hive 高阶使用](/uhadoop/developer/hive/advanced)。需要使用 Spark SQL 时见[Spark 开发指南](/uhadoop/developer/spark/develop)。

## 在 Hue 中执行 SQL

Hue 的 Hive 编辑器通过 HiveServer2 执行 SQL 查询。连接、执行查询和查看结果的步骤见[Hue 基础使用](/uhadoop/developer/hue/basic)。Hue 中执行 Hive SQL 报错时，处理方法见[Hue 常见问题](/uhadoop/developer/hue/faq)和[Hive 常见问题](/uhadoop/developer/hive/faq)。

## 相关页面

- [Hive概述](/uhadoop/developer/hive/overview)介绍组件架构、端口和配置路径。
- [Hive 高阶使用](/uhadoop/developer/hive/advanced)介绍服务重启、参数配置和调优。
- [Hive 开发指南](/uhadoop/developer/hive/develop)介绍 UDF 和 RegexSerDe 开发。
- [Hive 最佳实践](/uhadoop/developer/hive/best-practices)介绍 HBase 外部表和引擎实践建议。
- [Hive 常见问题](/uhadoop/developer/hive/faq)汇总常见问题。
- [Hive FAQ](/uhadoop/user/hive)提供用户侧问题汇总。
