# Hive 服务概览

Hive 是 UHadoop 集群中的数据仓库组件，使用 SQL 查询和分析存储在 HDFS 与 HBase 中的数据。Hive 将 SQL 语句转换为 MapReduce 或 Tez 作业执行。UHadoop 集群部署 Hive 3.1.3，运行在 Hadoop 3.3.4 之上。文中 `uhadoop-******-master1` 和 `uhadoop-******-master2` 表示两个 Master 节点的主机名，`******` 为实际集群标识。

## 部署与运行方式

Hive 安装目录为 `/home/hadoop/hive`，该路径是指向版本目录的软链接。`hive` 和 `beeline` 命令已加入 PATH。相关命令以 `hadoop` 用户在 Master 或 Client 节点执行。集群访问方式见[集群访问](/uhadoop/developer/access)，Client 节点说明见[客户端管理](/uhadoop/guide/client/index)。

HiveServer2 运行在 master2 上，监听 10000 端口，提供 Beeline 和 JDBC 访问。Hive Metastore 的地址配置在 `hive-site.xml` 中，指向 `thrift://uhadoop-******-master1:9083,thrift://uhadoop-******-master2:9083`。`hive-metastore` 服务运行在 master1 上，两个 Master 节点的 9083 端口均已开放。

元数据存储使用 master1 上的 MySQL 数据库，Hive 仓库目录为 `/user/hive/warehouse`。集群支持元数据独立管理，说明见[元数据管理](/uhadoop/guide/instance/metadb)。

Hive 默认执行引擎为 MapReduce，即 `hive.execution.engine=mr`。集群已安装 Tez 0.10.2，安装路径为 `/home/hadoop/tez`，在会话中设置 `hive.execution.engine=tez` 后可以使用 Tez 执行查询。集群已配置 Hive on Spark 依赖，在会话中设置 `hive.execution.engine=spark` 后可以使用 Spark 执行查询。需要通过 Spark SQL 访问 Hive 时见[Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)。

## 服务与端口

Hive 相关服务和默认端口如下。完整端口列表见[端口配置](/uhadoop/port)。

| 服务 | 部署节点 | 默认端口 | 说明 |
| --- | --- | --- | --- |
| HiveServer2 | master2 | 10000 | Beeline 和 JDBC 连接地址 |
| Hive Metastore | master1、master2 | 9083 | Metastore Thrift 服务 |
| 元数据库 | master1 | 以实际部署为准 | 存储 Hive 元数据的 MySQL 数据库 |

## 配置与日志路径

| 项目 | 路径 | 说明 |
| --- | --- | --- |
| 安装目录 | `/home/hadoop/hive` | 指向版本目录的软链接 |
| 配置目录 | `/home/hadoop/hive/conf` | 主配置文件为 `hive-site.xml` |
| 日志目录 | `/var/log/hive` | Hive 服务日志 |
| 仓库目录 | `/user/hive/warehouse` | Hive 表数据的默认 HDFS 目录 |
| Tez 目录 | `/home/hadoop/tez` | Tez 0.10.2 安装目录 |

## 访问方式

Hive 提供以下访问方式。

- Hive CLI 在 Master 或 Client 节点通过 `hive` 命令使用，适合本地执行 SQL 和脚本。
- Beeline 通过 JDBC 连接 master2 上的 HiveServer2，连接地址为 `jdbc:hive2://uhadoop-******-master2:10000/default`。
- Java 程序使用 Hive JDBC 驱动连接 HiveServer2。
- Hue 的 Hive 编辑器可以提交 SQL 查询，使用方法见[Hue 基本使用](/uhadoop/developer/hue/usage)。

命令示例、SQL 操作和 JDBC 示例见[Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)。

## 相关页面

以下页面提供 Hive 的连接、开发和运维说明。

- 连接 Hive 并执行 SQL 见[Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)。
- UDF、RegexSerDe 和 HBase 外部表见[Hive 开发与扩展](/uhadoop/developer/hive/develop)。
- 服务重启、参数配置和常见问题见[Hive 运维管理](/uhadoop/developer/hive/operations)。
- 常见问题汇总见 [Hive FAQ](/uhadoop/user/hive)。
- 端口说明见[端口配置](/uhadoop/port)。
- Hue 中的 Hive 查询见[Hue 基本使用](/uhadoop/developer/hue/usage)。
