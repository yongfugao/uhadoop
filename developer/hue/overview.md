# Hue 使用说明

Hue 是 UHadoop 集群的 Web 界面，提供 Hive SQL 查询、HDFS 文件浏览、Spark Notebook、工作流配置和作业查看等功能。集群部署 Hue 4.11.0，服务进程以 `hadoop` 用户在 master1 上运行。文中 `uhadoop-******-master1` 和 `uhadoop-******-master2` 表示两个 Master 节点主机名，`******` 为实际集群标识。

## 部署与访问

Hue 安装目录为 `/home/hadoop/hue`，服务名为 `hue`，HTTP 端口为 `8888`。Hue 服务默认已启动。集群未安装 Hue 时，在控制台[服务管理](/uhadoop/guide/service/index)页面开启 Hue 服务。

通过 master1 绑定 EIP 并在防火墙中开放 8888 端口访问 Hue，也可以按[服务WebUI接入指南](/uhadoop/developer/webui)中的 Windows 云主机方式访问。

## 配置与路径

| 项目 | 路径或值 | 说明 |
| --- | --- | --- |
| 安装目录 | `/home/hadoop/hue` | Hue 4.11.0 安装目录 |
| 配置文件 | `/home/hadoop/hue/desktop/conf/hue.ini` | Hue 主配置文件 |
| 日志目录 | `/var/log/hue` | Hue 服务日志 |
| 服务名 | `hue` | 服务管理脚本名称 |
| HTTP 端口 | `8888` | `http_port=8888` |

## 集成组件

`hue.ini` 已预配置以下服务连接。

| 组件 | 配置或地址 | 说明 |
| --- | --- | --- |
| HDFS | `http://uhadoop-******-master1:14000/webhdfs/v1` | 通过 HttpFS 访问 HDFS |
| HDFS 默认文件系统 | `hdfs://Ucluster:8020` | `fs_defaultfs` |
| Hadoop 配置目录 | `/home/hadoop/conf` | Hue 读取的 Hadoop 配置 |
| HiveServer2 | `uhadoop-******-master2:10000` | `hive_server_host` 和 `hive_server_port` |
| Hive 配置目录 | `/home/hadoop/hive/conf` | `hive_conf_dir` |
| YARN ResourceManager | master1、master2 的 23188 端口 | YARN Web UI 和作业信息 |
| JobHistory | `http://uhadoop-******-master2:19888` | `history_server_api_url` |
| Livy | master1 的 8998 端口 | Hue Spark Notebook 使用的 Livy 0.8.0 |

`hue.ini` 中包含 `filebrowser`、`beeswax`、`spark`、`notebook`、`oozie`、`jobbrowser`、`hbase`、`sqoop`、`pig`、`impala`、`useradmin` 和 `security` 等应用配置。实际可用功能取决于集群是否安装对应服务。例如 Hive SQL 查询需要 HiveServer2，Spark Notebook 需要 Spark 和 Livy，工作流需要 Oozie。

## 首次登录与账号

Hue 使用 `AllowFirstUserDjangoBackend` 认证方式。首次访问 Hue 时创建的账号会成为管理员账号。建议使用 `hadoop` 作为管理员用户名，并在首次登录后修改密码。

Hue 页面不提供密码重置入口。忘记管理员密码时，通过 master1 上的 Hue 元数据库重置，操作步骤见[Hue 常见问题](/uhadoop/developer/hue/faq)和 [Hue FAQ](/uhadoop/user/hue)。

## 相关页面

- 登录、文件浏览、Hive SQL、Spark Notebook 和用户管理见[Hue 基础使用](/uhadoop/developer/hue/basic)。
- Oozie 工作流、Livy 集成和服务运维见[Hue 高阶使用](/uhadoop/developer/hue/advanced)。
- 日常使用建议见[Hue 最佳实践](/uhadoop/developer/hue/best-practices)。
- 常见问题见[Hue 常见问题](/uhadoop/developer/hue/faq)和 [Hue FAQ](/uhadoop/user/hue)。
- 访问方式和端口见[服务WebUI接入指南](/uhadoop/developer/webui)和[端口配置](/uhadoop/port)。
- 服务管理入口见[服务管理](/uhadoop/guide/service/index)。
- Hive 组件说明见[Hive概述](/uhadoop/developer/hive/overview)，Spark 组件说明见[Spark概述](/uhadoop/developer/spark/overview)。
