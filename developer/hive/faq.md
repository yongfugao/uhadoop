# Hive 常见问题

本文汇总 Hive 的常见问题。更多用户侧问题见 [Hive FAQ](/uhadoop/user/hive)。

## 执行 SQL 慢，是否支持 Hive on Spark

支持 Hive on Spark 的集群可以在 Hive 会话中执行以下语句切换执行引擎。

```sql
SET hive.execution.engine=spark;
```

也可以使用 Spark SQL 代替，见[Spark 开发指南](/uhadoop/developer/spark/develop)，或启用 Spark ThriftServer（见[Spark 高阶使用](/uhadoop/developer/spark/advanced)），通过 Beeline 连接。执行引擎和 Tez 配置见[Hive 基础使用](/uhadoop/developer/hive/basic)。

## 执行 SQL 时 Map 或 Reduce 任务内存不足

日志中出现 `running beyond physical memory limits` 时，使用以下语句增大 Map 或 Reduce 任务可用的内存。

```sql
SET mapreduce.map.memory.mb=XXX;
SET mapreduce.reduce.memory.mb=XXX;
```

`XXX` 为内存值，单位为 MB。多个任务都出现该问题时，可以在 `/home/hadoop/hive/conf/hive-site.xml` 中添加配置。参数值不要超过 YARN 可分配的资源，配置方法见[Hive 高阶使用](/uhadoop/developer/hive/advanced)。

## 通过 JDBC 提交任务提示文件权限不足

连接 Hive 时使用 `hadoop` 用户，密码保持为空。Java 示例中连接地址为 `jdbc:hive2://uhadoop-******-master2:10000/default`，用户名使用 `hadoop`。

## 执行 SQL 速度很慢

Hive 默认对简单 `SELECT` 操作不启动 Map 任务。可以在命令中指定 `hive.fetch.task.conversion=none`，或配置在 `/home/hadoop/hive/conf/hive-site.xml` 中，强制启动 Map 任务。

```bash
hive -e "set hive.fetch.task.conversion=none; select * from test_hive;"
```

## Hue 中执行 Hive SQL 报错 Couldn't find log associated with operation handle

先确认 master2 节点上的 `/tmp/hadoop/operation_logs/` 目录是否存在，是否被删除或修改了权限。该目录存放 Hive 客户端的日志，上述操作会导致 HiveServer2 写日志失败。在 master2 上执行 `service hive-server2 restart` 重启 HiveServer2 服务可以解决。详见 [Hue FAQ](/uhadoop/user/hue)。

## Beeline 或 JDBC 无法连接 HiveServer2

先确认 master2 节点的 `10000` 端口处于监听状态，并检查 HiveServer2 服务。在 master2 上执行 `service hive-server2 status`，服务异常时执行 `service hive-server2 restart`，日志位于 `/var/log/hive`。连接地址使用 master2 主机名 `jdbc:hive2://uhadoop-******-master2:10000/default`，用户名为 `hadoop`，密码为空。修改 Hive 配置或安装数据湖连接器后需要重启 Hive 服务，使 HiveServer2 重新加载配置。

## 相关页面

- [Hive概述](/uhadoop/developer/hive/overview)介绍组件结构和执行引擎。
- [Hive 基础使用](/uhadoop/developer/hive/basic)介绍连接方式、SQL 操作和执行引擎切换。
- [Hive 高阶使用](/uhadoop/developer/hive/advanced)介绍服务重启、参数配置和调优。
- [Hive 开发指南](/uhadoop/developer/hive/develop)介绍 UDF 和 RegexSerDe 开发。
- [Hive 最佳实践](/uhadoop/developer/hive/best-practices)介绍 HBase 外部表、表设计、数据湖表查询和引擎实践建议。
- [Hive FAQ](/uhadoop/user/hive)和[Hue FAQ](/uhadoop/user/hue)提供用户侧问题汇总。
- [Hue 常见问题](/uhadoop/developer/hue/faq)介绍 Hue 相关报错处理。
