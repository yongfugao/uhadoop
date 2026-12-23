# Hue 基础使用

本文介绍 Hue 的登录、文件浏览、Hive SQL 查询、Spark Notebook、作业查看和用户组管理。访问 Hue 前确认集群已开启 Hue，并可以从浏览器访问 master1 的 8888 端口，访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

## 登录

打开 Hue 页面后首次登录会创建管理员账号，账号说明见[Hue 使用说明](/uhadoop/developer/hue/overview)。登录后可以在用户菜单中修改密码。忘记密码时按[Hue 常见问题](/uhadoop/developer/hue/faq)处理。

## 文件浏览

Hue 的 File Browser 通过 master1 的 HttpFS 服务访问 HDFS，配置地址为 `http://uhadoop-******-master1:14000/webhdfs/v1`，默认文件系统为 `hdfs://Ucluster:8020`。在 File Browser 中可以浏览 HDFS 目录、上传和下载文件、创建目录、重命名文件以及删除文件。

HDFS 文件和命令说明见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)和[HDFS概述](/uhadoop/developer/hdfs/overview)。

## Hive SQL 查询

Hue 的 Hive 编辑器（`beeswax`）连接 master2 上的 HiveServer2，端口为 10000，Hive 配置目录为 `/home/hadoop/hive/conf`。在 Hive 编辑器中选择数据库，输入 SQL 语句并执行，然后查看查询结果和日志。

Hive 连接方式和 SQL 示例见[Hive 基础使用](/uhadoop/developer/hive/basic)，组件说明见[Hive概述](/uhadoop/developer/hive/overview)。在 Hue 中执行 Hive SQL 提示 `Couldn't find log associated with operation handle` 时，按[Hue 常见问题](/uhadoop/developer/hue/faq)处理。

## Spark Notebook

Hue 的 Spark Notebook 通过 master1 上的 Livy 0.8.0 服务提交 Spark 和 PySpark 作业，Livy 端口为 8998，服务脚本为 `livyserver`。使用 Notebook 前确认集群已安装 Spark，且 Livy 服务正在运行。

页面提示 `The app won't work without a running Livy Spark Server` 时，检查 Livy 服务状态，方法见[Hue 常见问题](/uhadoop/developer/hue/faq)。Spark 交互式开发见[Spark 开发指南](/uhadoop/developer/spark/develop)。

## 查看作业

Hue 的 Job Browser 可以查看 YARN 应用。`hue.ini` 中已配置 YARN ResourceManager 地址为 master1 和 master2 的 23188 端口，JobHistory 地址为 `http://uhadoop-******-master2:19888`。YARN 或 JobHistory 服务未开启时，对应作业信息不可用。

YARN 应用查看方法见[YARN概述](/uhadoop/developer/yarn/overview)。

## 用户与组管理

Hue 使用 `useradmin` 应用管理用户和组。管理员登录后进入管理用户页面创建用户，在组页面创建组，选择组后设置权限并保存。首次登录和管理员账号说明见[Hue 使用说明](/uhadoop/developer/hue/overview)。

## 添加配置

Hue 主配置文件为 `/home/hadoop/hue/desktop/conf/hue.ini`。可以通过控制台**服务管理**页面的参数配置修改 Hue 参数，也可以直接修改 `hue.ini` 后重启 Hue 服务使配置生效。配置项和日志目录说明见[Hue 高阶使用](/uhadoop/developer/hue/advanced)。

## 调整 YARN 队列

在 Hue 的 Hive 或 Spark 编辑器中，可以通过会话参数指定使用的 YARN 队列。Hive on MapReduce 使用 `mapreduce.job.queuename`，Hive on Tez 使用 `tez.queue.name`，Spark SQL 使用 `spark.yarn.queue`。参数值填写控制台 YARN 队列管理页面中配置的队列名称，修改后重新执行查询或重启对应服务。

## 相关页面

- 访问登录、集成组件和账号说明见[Hue 使用说明](/uhadoop/developer/hue/overview)。
- Oozie 工作流、Livy 集成和服务运维见[Hue 高阶使用](/uhadoop/developer/hue/advanced)。
- 日常使用建议见[Hue 最佳实践](/uhadoop/developer/hue/best-practices)。
- 常见问题见[Hue 常见问题](/uhadoop/developer/hue/faq)和 [Hue FAQ](/uhadoop/user/hue)。
- Hive 连接和 SQL 见[Hive 基础使用](/uhadoop/developer/hive/basic)，Spark 交互式开发见[Spark 开发指南](/uhadoop/developer/spark/develop)。
- HDFS 文件和命令见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)，YARN 作业查看见[YARN概述](/uhadoop/developer/yarn/overview)。
- 访问方式和端口见[服务WebUI接入指南](/uhadoop/developer/webui)和[端口配置](/uhadoop/port)。
