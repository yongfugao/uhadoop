# HDFS 最佳实践

本文汇总 HDFS 数据均衡、回收站配置和读写注意事项。HDFS 命令以 `hadoop` 用户在 Master 或 Client 节点执行。

## 数据均衡

新增或扩容 Core 节点后，可以执行数据均衡。控制台提供**数据均衡**功能，操作说明见[数据均衡](/uhadoop/guide/instance/balance)。

也可以在 Master 节点使用命令启动均衡。例如 `/home/hadoop/sbin/start-balancer.sh -threshold 10` 或 `hdfs balancer -threshold 10` 以阈值 10 启动数据均衡。阈值的含义是 DataNode 磁盘使用率与集群平均使用率的差值，当差值小于阈值时均衡退出。默认值为 10。

数据均衡会占用网络和磁盘资源，可能影响 HDFS 读写和 YARN 任务执行，建议在业务低峰期执行。均衡带宽由 `hdfs-site.xml` 中的 `dfs.balance.bandwidthPerSec` 控制，单位为字节每秒。例如：

```xml
<property>
    <name>dfs.balance.bandwidthPerSec</name>
    <value>10485760</value>
</property>
```

`10485760` 字节每秒等于 10 MiB/s。带宽数值设置过大可能影响正常的 HDFS 读写和 YARN 任务执行。通过控制台**服务管理** > **参数配置**修改 `hdfs-site.xml` 中的参数，修改后需要重启 Hadoop 服务才能生效。

## 配置回收站

HDFS 默认开启回收站，`fs.trash.interval=7320`，单位为分钟，约 5 天。`fs.trash.checkpoint.interval` 是检查周期，默认值等于 `fs.trash.interval`。

删除文件时，不带 `-skipTrash` 的 `hadoop fs -rm` 会将文件移入 `.Trash` 目录。文件按 `yyMMddHHmm` 形式生成检查点，检查周期和保留时间都为 7320 分钟时，文件通常会在 5 到 10 天后被清理。带 `-skipTrash` 的删除操作直接释放空间，不经过回收站。

需要调整保留时间或检查周期时，在控制台**服务管理** > **参数配置**中修改 `hdfs-site.xml` 的 `fs.trash.interval` 和 `fs.trash.checkpoint.interval`，修改后重启 Hadoop 服务生效。回收站占用空间和清理的更多说明见[HDFS 常见问题](/uhadoop/developer/hdfs/faq)，删除命令见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)。

## 读写注意事项

- 客户端和应用程序使用 `hdfs://Ucluster/path` 访问 HDFS。客户端会自动切换 Active NameNode，不要在应用中写死 Master 节点 IP。
- HDFS 支持多个客户端并发读取同一文件，也支持一个客户端写入时其他客户端读取，但不支持多个客户端同时写入同一文件。获得 NameNode 写权限的客户端会锁定正在写入的数据块，直到操作完成。
- 使用 `hadoop fs -rm` 删除的文件会进入回收站。需要立即释放空间时使用 `-skipTrash`。
- 读数据响应慢或出现 `Slow BlockReceiver write data to disk cost` 警告时，检查磁盘 IO、节点 GC 和网络带宽，详见[HDFS 常见问题](/uhadoop/developer/hdfs/faq)。
- 修改参数时通过控制台**服务管理** > **参数配置**完成，修改后重启 Hadoop 服务生效。

## 相关页面

- [HDFS概述](/uhadoop/developer/hdfs/overview)介绍集群角色、端口和访问方式。
- [HDFS 基础使用](/uhadoop/developer/hdfs/basic)介绍常用文件命令和删除命令。
- [HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)介绍服务重启、状态检查和副本调整。
- [HDFS 开发指南](/uhadoop/developer/hdfs/develop)介绍 WebHDFS、HttpFS 和 Java 客户端访问。
- [HDFS 常见问题](/uhadoop/developer/hdfs/faq)汇总常见问题和排查方法。
- [数据均衡](/uhadoop/guide/instance/balance)介绍控制台数据均衡操作。
- [Hadoop FAQ](/uhadoop/user/hadoop)提供用户侧问题汇总。
