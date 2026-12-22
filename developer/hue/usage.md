# Hue 基本使用

本文介绍 Hue 的登录、文件浏览、Hive SQL 查询、Spark Notebook、作业查看和工作流配置。访问 Hue 前确认集群已开启 Hue 并可以从浏览器访问 master1 的 8888 端口，访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

## 登录与修改密码

打开 Hue 页面后首次登录会创建管理员账号，账号说明见[Hue 服务概览](/uhadoop/developer/hue/overview)。登录后可以在用户菜单中修改密码。Hue 页面不提供密码重置入口，忘记密码时的处理方法见 [Hue FAQ](/uhadoop/user/hue)。

## 文件浏览

Hue 的 File Browser 通过 master1 的 HttpFS 服务访问 HDFS，配置地址为 `http://uhadoop-******-master1:14000/webhdfs/v1`，默认文件系统为 `hdfs://Ucluster:8020`。在 File Browser 中可以浏览 HDFS 目录、上传和下载文件、创建目录、重命名文件以及删除文件。

HDFS 命令和接口说明见[HDFS 命令参考](/uhadoop/developer/hdfs/commands)和[HDFS 服务概览](/uhadoop/developer/hdfs/overview)。

## Hive SQL 查询

Hue 的 Hive 编辑器（`beeswax`）连接 master2 上的 HiveServer2，端口为 10000，Hive 配置目录为 `/home/hadoop/hive/conf`。在 Hive 编辑器中选择数据库后输入 SQL 语句并执行，可以查看查询结果和日志。

Hive 连接方式、SQL 示例和权限说明见[Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)，组件说明见[Hive 服务概览](/uhadoop/developer/hive/overview)。在 Hue 中执行 Hive SQL 提示 `Couldn't find log associated with operation handle` 时，处理方法见[Hue 用户与运维](/uhadoop/developer/hue/operations)和 [Hue FAQ](/uhadoop/user/hue)。

## Spark Notebook

Hue 的 Spark Notebook 通过 master1 上的 Livy 0.8.0 服务提交 Spark 和 PySpark 作业，Livy 端口为 8998，服务脚本为 `livyserver`。使用 Notebook 前需要集群已安装 Spark，且 Livy 服务正在运行。

如果页面提示 `The app won't work without a running Livy Spark Server`，检查 Livy 服务是否运行，检查方法见[Hue 用户与运维](/uhadoop/developer/hue/operations)和 [Hue FAQ](/uhadoop/user/hue)。Spark 交互式环境和 Hive 访问见[Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)。

## 查看作业

Hue 的 Job Browser 可以查看 YARN 应用。`hue.ini` 中已配置 YARN ResourceManager 地址为 master1 和 master2 的 23188 端口，JobHistory 地址为 `http://uhadoop-******-master2:19888`。YARN 或 JobHistory 服务未开启时，对应的作业信息不可用。

YARN 应用查看命令和日志说明见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)。

## 配置工作流

Hue 的工作流功能依赖 Oozie。使用前在集群[服务管理](/uhadoop/guide/service/index)页面开启 Oozie 服务，并确认集群已安装工作流动作所需的 Spark、Hive、Sqoop 等服务。Oozie 工作流的命令行配置见[Oozie 开发指南](/uhadoop/developer/ooziedev)。配置步骤如下。

1. 在 Hue 中打开 Workflows 编辑器，点击 Create 新建工作流。
2. 在 Settings 中设置 Workspace 为 HDFS 目录，例如 `/user/hadoop/workspaces`，并添加 `input` 和 `output` 两个变量。
3. 将 Spark 动作拖到工作流中，设置 Jar 路径、main class 和参数。Jar 路径是相对于 Workspace 的 HDFS 路径，例如 `lib/oozie-examples.jar` 对应 `/user/hadoop/workspaces/lib/oozie-examples.jar`。需要先将 jar 放到对应的 HDFS 目录。main 方法的参数可以引用变量 `${input}` 和 `${output}`。
4. 添加 Hive 动作时选择 HiveServer2，将准备好的 SQL 脚本上传到 HDFS，并在动作中配置脚本路径和参数。
5. 添加 Sqoop 动作时选择 Sqoop1，填写需要执行的 Sqoop 命令。密码不要添加额外引号，Hue 会把 `-p` 参数后面的内容全部当作密码。Sqoop 任务会分发到集群节点，需要保证所有节点对目标数据库有读写权限。
6. 保存工作流。

## 相关页面

以下页面提供 Hue 的相关说明。

- 组件架构、配置路径和账号说明见[Hue 服务概览](/uhadoop/developer/hue/overview)。
- 用户组管理、服务重启和常见问题见[Hue 用户与运维](/uhadoop/developer/hue/operations)。
- Hive 查询和连接方式见[Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)。
- Spark 交互式开发和 Hive 访问见[Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)。
- HDFS 文件和命令见[HDFS 服务概览](/uhadoop/developer/hdfs/overview)和[HDFS 命令参考](/uhadoop/developer/hdfs/commands)。
- Oozie 工作流配置见[Oozie 开发指南](/uhadoop/developer/ooziedev)。
- 访问方式和端口见[服务WebUI接入指南](/uhadoop/developer/webui)和[端口配置](/uhadoop/port)。
- 常见问题见 [Hue FAQ](/uhadoop/user/hue)。
