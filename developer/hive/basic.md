# Hive 基础使用

本文介绍 Hive 的连接方式和基础 SQL 操作。命令以 `hadoop` 用户在 Master 或 Client 节点执行。文中 `uhadoop-******-master2` 表示 master2 节点主机名，`******` 为实际集群标识。

## 前提条件

- 集群已安装 Hive 服务，安装目录为 `/home/hadoop/hive`，`hive` 和 `beeline` 命令已加入 PATH。
- HiveServer2 部署在 master2 的 10000 端口，Hive Metastore 使用 master1、master2 的 9083 端口。
- 通过 Master 或 Client 节点访问集群，集群访问方式见[集群访问](/uhadoop/developer/access)。

## 连接方式

### Hive CLI

在 Master 或 Client 节点执行 `hive --version` 查看版本，当前集群返回 Hive 3.1.3。执行 `hive` 进入交互式命令行。

### Beeline

使用 Beeline 连接 master2 上的 HiveServer2。

```bash
beeline -u 'jdbc:hive2://uhadoop-******-master2:10000/default'
```

用户名和密码可以为空。也可以在交互式 `beeline` 会话中执行 `!connect jdbc:hive2://uhadoop-******-master2:10000/default;` 连接。执行单条 SQL 时使用 `-e` 参数。

```bash
beeline -u 'jdbc:hive2://uhadoop-******-master2:10000/default' -e "show databases;"
```

Python 程序可以使用 `pyhive` 等支持 HiveServer2 协议的客户端库连接 `uhadoop-******-master2:10000`。

### JDBC 连接

Java 程序使用 `org.apache.hive.jdbc.HiveDriver` 连接 HiveServer2，用户名和密码可以为空。

```java
Class.forName("org.apache.hive.jdbc.HiveDriver");
Connection con = DriverManager.getConnection(
        "jdbc:hive2://uhadoop-******-master2:10000/default", "", "");
Statement stmt = con.createStatement();
ResultSet rs = stmt.executeQuery("SELECT 1");
```

通过 JDBC 或 Beeline 提交任务提示文件权限不足时，使用 `hadoop` 用户连接，密码保持为空。相关说明见[Hive 常见问题](/uhadoop/developer/hive/faq)。

### Hue

Hue 的 Hive 编辑器通过 HiveServer2 执行 SQL 查询，连接和使用方法见[Hue 基础使用](/uhadoop/developer/hue/basic)。

## 基础操作

以下 SQL 演示创建测试表、写入数据、查询、统计和删除测试表的流程。测试表名为 `test_hive`，执行完成后会被删除。

```sql
CREATE TABLE test_hive (id INT, name STRING);
INSERT INTO test_hive VALUES (1, 'test_ucloud'), (2, 'test_hive');
SELECT * FROM test_hive;
SELECT COUNT(*) FROM test_hive;
DROP TABLE test_hive;
```

也可以在命令行直接执行 SQL 或脚本。

```bash
hive -e "show databases;"
hive -f query.sql
```

## 执行引擎

Hive 默认使用 MapReduce 引擎。集群已安装 Tez 0.10.2，可以在 Hive CLI 或 Beeline 会话中切换执行引擎。

```sql
SET hive.execution.engine=tez;
```

切回 MapReduce 引擎执行 `SET hive.execution.engine=mr;`。集群同时支持使用 Spark 作为 Hive 执行引擎，执行 `SET hive.execution.engine=spark;` 后，查询通过 Hive on Spark 执行。

该设置只对当前会话生效。需要持久修改时，在 `hive-site.xml` 中设置 `hive.execution.engine`，修改方法见[Hive 高阶使用](/uhadoop/developer/hive/advanced)。需要使用 Spark SQL 时见[Spark 开发指南](/uhadoop/developer/spark/develop)。

## 相关页面

- [Hive概述](/uhadoop/developer/hive/overview)介绍组件结构和执行引擎。
- [Hive 高阶使用](/uhadoop/developer/hive/advanced)介绍作业调优、HiveServer2、参数配置和服务运维。
- [Hive 开发指南](/uhadoop/developer/hive/develop)介绍 UDF 和 RegexSerDe 开发。
- [Hive 最佳实践](/uhadoop/developer/hive/best-practices)介绍 HBase 外部表和引擎实践建议。
- [Hive 常见问题](/uhadoop/developer/hive/faq)汇总常见问题。
- [Hive FAQ](/uhadoop/user/hive)提供用户侧问题汇总。
