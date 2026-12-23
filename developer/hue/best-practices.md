# Hue 最佳实践

本文总结 Hue 在文件浏览、Hive 查询、Spark Notebook 和工作流场景中的使用建议。具体操作见[Hue 基础使用](/uhadoop/developer/hue/basic)和[Hue 高阶使用](/uhadoop/developer/hue/advanced)。

## 文件浏览

File Browser 适合日常浏览目录和管理文件。需要批量处理或编写脚本时，使用 HDFS 命令行，命令见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)。上传和下载前确认目标目录存在，并检查执行用户对 HDFS 路径的权限。

## Hive 查询

Hive 编辑器依赖 master2 上的 HiveServer2。执行 SQL 前在编辑器中选择数据库，执行后查看查询结果和日志。遇到日志查找失败的错误时，按[Hue 常见问题](/uhadoop/developer/hue/faq)检查 master2 的 `/tmp/hadoop/operation_logs/` 目录并重启 HiveServer2。SQL 用法参考[Hive 基础使用](/uhadoop/developer/hive/basic)。

## Spark Notebook

使用 Spark Notebook 前确认集群已安装 Spark，且 Livy 服务正在运行。Notebook 提交的作业可以在 Job Browser 中查看 YARN 应用状态，YARN 查看见[YARN概述](/uhadoop/developer/yarn/overview)。master 节点出现残留 LivyServer 进程时，按[Hue 常见问题](/uhadoop/developer/hue/faq)配置定时清理脚本。

## 工作流

使用 Oozie 工作流前开启 Oozie 服务，并确认工作流动作依赖的 Spark、Hive 和 Sqoop 服务已安装。先将 jar 和 SQL 脚本放到 HDFS 的 Workspace 目录，再在动作中引用相对路径或 `${input}`、`${output}` 变量。Sqoop 动作的密码不要加额外引号，同时确认集群所有节点可以访问目标数据库。配置步骤见[Hue 高阶使用](/uhadoop/developer/hue/advanced)，命令行配置见[Oozie 开发指南](/uhadoop/developer/ooziedev)。

## 运维

修改 `hue.ini` 后重启 Hue 服务。重启优先使用控制台[服务管理](/uhadoop/guide/service/index)，也可以执行 `service hue restart`。服务异常时查看 `/var/log/hue` 下的日志。忘记密码或 Spark Notebook 无法启动时，先查看[Hue 常见问题](/uhadoop/developer/hue/faq)。

## 相关页面

- 访问登录、集成组件和账号说明见[Hue 使用说明](/uhadoop/developer/hue/overview)。
- 登录、文件浏览、Hive SQL、Spark Notebook 和用户管理见[Hue 基础使用](/uhadoop/developer/hue/basic)。
- Oozie 工作流、Livy 集成和服务运维见[Hue 高阶使用](/uhadoop/developer/hue/advanced)。
- 常见问题见[Hue 常见问题](/uhadoop/developer/hue/faq)和 [Hue FAQ](/uhadoop/user/hue)。
- Hive SQL 见[Hive 基础使用](/uhadoop/developer/hive/basic)，Spark 开发见[Spark 开发指南](/uhadoop/developer/spark/develop)。
- HDFS 命令见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)，YARN 查看见[YARN概述](/uhadoop/developer/yarn/overview)。
- 控制台服务管理见[服务管理](/uhadoop/guide/service/index)，WebUI 访问见[服务WebUI接入指南](/uhadoop/developer/webui)。
