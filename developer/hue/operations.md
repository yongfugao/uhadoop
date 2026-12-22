# Hue 用户与运维

本文介绍 Hue 的用户和组权限管理、服务重启、配置日志和常见问题处理。控制台服务管理入口见[服务管理](/uhadoop/guide/service/index)。

## 用户与组管理

Hue 使用 `useradmin` 应用管理用户和组。管理员登录后进入管理用户页面，在用户页面可以创建用户，在组页面可以创建组，选择组后设置权限并保存。首次登录和管理员账号的说明见[Hue 服务概览](/uhadoop/developer/hue/overview)。

## 重启 Hue 服务

优先在控制台重启 Hue 服务。进入集群管理的[服务管理](/uhadoop/guide/service/index)页面，选择 Hue 服务后执行重启。如果集群未安装 Hue，可以在服务管理页面开启 Hue 服务。

也可以在 master1 节点执行 `service hue restart` 重启 Hue 服务。

## 配置与日志

Hue 配置文件为 `/home/hadoop/hue/desktop/conf/hue.ini`，日志目录为 `/var/log/hue`。修改 `hue.ini` 后需要重启 Hue 服务使配置生效。

`hue.ini` 中的主要配置如下。

| 配置项 | 当前配置值 | 说明 |
| --- | --- | --- |
| `http_port` | `8888` | Hue HTTP 端口 |
| HDFS HttpFS 地址 | `http://uhadoop-******-master1:14000/webhdfs/v1` | 文件浏览使用 |
| `fs_defaultfs` | `hdfs://Ucluster:8020` | HDFS 默认文件系统 |
| HiveServer2 地址 | `uhadoop-******-master2:10000` | `hive_server_host` 和 `hive_server_port` |
| `hive_conf_dir` | `/home/hadoop/hive/conf` | Hive 配置目录 |
| YARN ResourceManager | master1、master2 的 23188 端口 | YARN Web UI |
| JobHistory 地址 | `http://uhadoop-******-master2:19888` | `history_server_api_url` |

## 常见问题

以下问题在 Hue 使用中比较常见，详细排查步骤见 [Hue FAQ](/uhadoop/user/hue)。

- Hue 中执行 Hive SQL 时提示 `Fetching results ran into the following error(s): Couldn't find log associated with operation handle: OperationHandler`，检查 master2 的 `/tmp/hadoop/operation_logs/` 目录是否存在以及权限是否正常，然后在 master2 执行 `service hive-server2 restart` 重启 HiveServer2。
- 忘记 Hue 密码时，Hue 页面不提供密码重置入口，需要通过 master1 上的 Hue 元数据库更新用户密码，具体步骤见 [Hue FAQ](/uhadoop/user/hue)。
- Hue 页面提示 `The app won't work without a running Livy Spark Server` 时，检查 master1 上的 Livy 服务（端口 8998，服务脚本 `livyserver`）是否运行，开启和修复方法见 [Hue FAQ](/uhadoop/user/hue)。
- 在 Hue 页面提交任务后 master 节点残留多个 LivyServer 进程时，可以按 [Hue FAQ](/uhadoop/user/hue) 中的脚本定时清理。

## 相关页面

以下页面提供 Hue 的使用、运维和访问说明。

- 组件架构、配置路径和账号说明见[Hue 服务概览](/uhadoop/developer/hue/overview)。
- 登录、文件浏览、Hive SQL、Spark Notebook 和工作流见[Hue 基本使用](/uhadoop/developer/hue/usage)。
- 常见问题汇总见 [Hue FAQ](/uhadoop/user/hue)。
- Hive 服务重启和运维见[Hive 运维管理](/uhadoop/developer/hive/operations)。
- 控制台服务管理见[服务管理](/uhadoop/guide/service/index)。
- WebUI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。
