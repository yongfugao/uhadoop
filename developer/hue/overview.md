# Hue 使用说明

Hue 是 UHadoop 集群的 Web 用户界面，提供 Hive SQL 查询、HDFS 文件浏览、Spark Notebook、工作流配置和作业查看等功能。集群部署 Hue 4.11.0，服务进程以 `hadoop` 用户在 master1 上运行。文中 `uhadoop-******-master1` 和 `uhadoop-******-master2` 表示两个 Master 节点主机名，`******` 为实际集群标识。

## 访问与登录

Hue 安装目录为 `/home/hadoop/hue`，服务名为 `hue`，HTTP 端口为 `8888`。通过 master1 的 EIP 并在防火墙中开放 8888 端口访问 Hue，也可以按[服务WebUI接入指南](/uhadoop/developer/webui)中的方式访问。

Hue 使用 `AllowFirstUserDjangoBackend` 认证方式，首次访问时创建的账号会成为管理员账号。建议使用 `hadoop` 作为管理员用户名，并在首次登录后修改密码。忘记密码时通过 master1 上的 Hue 元数据库重置，操作步骤见[Hue 常见问题](/uhadoop/developer/hue/faq)。

## 集成组件

`hue.ini` 已预配置 HDFS、HiveServer2、YARN、JobHistory 和 Livy 等连接。实际可用功能取决于集群安装的服务，例如 Hive SQL 查询需要 HiveServer2，Spark Notebook 需要 Spark 和 Livy，工作流需要 Oozie。配置路径、日志目录和连接参数见[Hue 高阶使用](/uhadoop/developer/hue/advanced)。

## 相关页面

- [Hue 基础使用](/uhadoop/developer/hue/basic)介绍登录、文件浏览、Hive SQL、Spark Notebook 和用户管理。
- [Hue 高阶使用](/uhadoop/developer/hue/advanced)介绍 Oozie 工作流、Livy 集成和服务运维。
- [Hue 最佳实践](/uhadoop/developer/hue/best-practices)介绍日常使用建议。
- [Hue 常见问题](/uhadoop/developer/hue/faq)汇总常见问题和处理方法。
- [服务WebUI接入指南](/uhadoop/developer/webui)和[端口配置](/uhadoop/port)介绍访问方式和端口。
- [Hive概述](/uhadoop/developer/hive/overview)和[Spark概述](/uhadoop/developer/spark/overview)介绍相关组件。
