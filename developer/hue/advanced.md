# Hue 高阶使用

本文介绍 Hue 的 Oozie 工作流配置、Livy 与 Spark Notebook 集成，以及服务重启、配置和日志操作。文中 `uhadoop-******-master1` 和 `uhadoop-******-master2` 表示两个 Master 节点主机名，`******` 为实际集群标识。

## 配置 Oozie 工作流

Hue 的工作流功能依赖 Oozie。使用前在集群[服务管理](/uhadoop/guide/service/index)页面开启 Oozie 服务，并确认集群已安装工作流动作需要的 Spark、Hive、Sqoop 等服务。Oozie 工作流的命令行配置见[Oozie 开发指南](/uhadoop/developer/ooziedev)。

配置步骤如下。

1. 在 Hue 中打开 Workflows 编辑器，点击 Create 新建工作流。
2. 在 Settings 中设置 Workspace 为 HDFS 目录，例如 `/user/hadoop/workspaces`，并添加 `input` 和 `output` 两个变量。
3. 将 Spark 动作拖到工作流中，设置 Jar 路径、main class 和参数。Jar 路径是相对于 Workspace 的 HDFS 路径，例如 `lib/oozie-examples.jar` 对应 `/user/hadoop/workspaces/lib/oozie-examples.jar`。先将 jar 放到对应 HDFS 目录。main 方法的参数可以引用变量 `${input}` 和 `${output}`。
4. 添加 Hive 动作时选择 HiveServer2，将准备好的 SQL 脚本上传到 HDFS，并在动作中配置脚本路径和参数。
5. 添加 Sqoop 动作时选择 Sqoop1，填写需要执行的 Sqoop 命令。密码不要添加额外引号，Hue 会把 `-p` 参数后面的内容全部当作密码。Sqoop 任务会分发到集群节点，所有节点都需要对目标数据库有读写权限。
6. 保存工作流。

## Livy 与 Spark Notebook

Spark Notebook 通过 master1 上的 Livy 服务提交作业，Livy 端口为 8998，服务脚本为 `livyserver`。使用前确认集群已安装 Spark，且 Livy 服务正常运行。

页面提示 `The app won't work without a running Livy Spark Server` 时，按[Hue 常见问题](/uhadoop/developer/hue/faq)检查 Livy 服务。master 节点残留多个 LivyServer 进程时，按[Hue 常见问题](/uhadoop/developer/hue/faq)中的脚本清理。Spark 组件说明见[Spark概述](/uhadoop/developer/spark/overview)，交互式开发见[Spark 开发指南](/uhadoop/developer/spark/develop)。

## 服务重启、配置与日志

优先在控制台重启 Hue 服务。进入集群管理的[服务管理](/uhadoop/guide/service/index)页面，选择 Hue 服务后执行重启。集群未安装 Hue 时，可以在该页面开启 Hue 服务。也可以在 master1 节点执行以下命令重启 Hue 服务。

```bash
service hue restart
```

Hue 配置文件为 `/home/hadoop/hue/desktop/conf/hue.ini`，日志目录为 `/var/log/hue`。修改 `hue.ini` 后重启 Hue 服务使配置生效。常用配置值如下。`http_port=8888`；HDFS HttpFS 为 `http://uhadoop-******-master1:14000/webhdfs/v1`；HiveServer2 为 `uhadoop-******-master2:10000`；YARN ResourceManager 使用 master1、master2 的 23188 端口；JobHistory 为 `http://uhadoop-******-master2:19888`；Livy 为 master1 的 8998 端口。

## 相关页面

- 访问登录、集成组件和账号说明见[Hue 使用说明](/uhadoop/developer/hue/overview)。
- 登录、文件浏览、Hive SQL、Spark Notebook 和用户管理见[Hue 基础使用](/uhadoop/developer/hue/basic)。
- 日常使用建议见[Hue 最佳实践](/uhadoop/developer/hue/best-practices)。
- 常见问题见[Hue 常见问题](/uhadoop/developer/hue/faq)和 [Hue FAQ](/uhadoop/user/hue)。
- Oozie 命令行配置见[Oozie 开发指南](/uhadoop/developer/ooziedev)。
- Spark 交互式开发见[Spark 开发指南](/uhadoop/developer/spark/develop)，YARN 作业查看见[YARN概述](/uhadoop/developer/yarn/overview)。
- 控制台服务管理见[服务管理](/uhadoop/guide/service/index)，WebUI 访问见[服务WebUI接入指南](/uhadoop/developer/webui)。
