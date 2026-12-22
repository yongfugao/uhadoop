

# Hive

## Hive执行sql任务太慢，是否可以支持hive on spark？

当前版本 UHadoop 的 Hive 支持 Hive on Spark。可以在 Hive 会话中执行以下语句切换执行引擎：

```
SET hive.execution.engine=spark;
```

也可以使用 [Spark SQL](/uhadoop/developer/spark/interactive) 代替，或者启用 Spark ThriftServer（见[Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)），通过 beeline 进行连接。执行引擎和 Tez 配置见[Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)。

## 执行SQL语句时，map/reduce任务内存不足怎么办？

如果在日志文件中看到出现running beyond physical memory limits错误，可以通过
```
set mapreduce.map.memory.mb=XXX
set mapreduce.reduce.memory.mb=XXX
```
等来增大map或reduce可以使用的内存数。如果多个任务都出现这个情况，可以在`/home/hadoop/hive/conf/hive-site.xml`里加入配置

## hive-server2 通过jdbc提交任务的时候报文件权限不足

可以在连接hive的时候使用hadoop用户，以java代码为例：

``` java
Connection con = DriverManager.getConnection("jdbc:hive2://ip:10000/default", "hadoop", "");
```

## 执行sql时速度很慢怎么办？

Hive默认的优化策略是对select这种简单操作，并不会启动map任务。可以通过在命令中指定hive.fetch.task.conversion=none这个参数，或者配置在/home/hadoop/hive/conf/hive-site.xml中来强制制启动map任务。

举例：
```
hive -e "set hive.fetch.task.conversion=none;select * from spark_testtable;"
```
