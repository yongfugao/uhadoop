# Hue 常见问题

本文列出 Hue 使用中的常见问题和处理方法。更多用户侧问题见 [Hue FAQ](/uhadoop/user/hue)，访问和端口说明见[服务WebUI接入指南](/uhadoop/developer/webui)。

## Hive SQL 提示找不到 operation log

在 Hue 中执行 Hive SQL 时提示 `Fetching results ran into the following error(s): Couldn't find log associated with operation handle: OperationHandler`。

1. 登录 master2 节点。
2. 检查 `/tmp/hadoop/operation_logs/` 目录是否存在，以及目录是否被删除或修改过权限。该目录保存 Hive 客户端日志，删除或权限异常会导致 HiveServer2 写日志失败。
3. 在 master2 节点执行以下命令重启 HiveServer2。

```bash
service hive-server2 restart
```

## 忘记 Hue 密码

Hue 首次登录会创建管理员账号，账号说明见[Hue 使用说明](/uhadoop/developer/hue/overview)。Hue 页面不提供密码重置入口，管理员可以登录 master1 节点上的 Hue 元数据库修改密码。

1. 登录 master1 节点。
2. 执行 `mysql` 进入 MySQL 命令行。
3. 执行以下 SQL，将 `<用户名>` 替换为实际用户名，将 `<加密后的密码字符串>` 替换为目标密码的 `pbkdf2_sha256` 加密字符串。

```sql
update hue.auth_user set password='<加密后的密码字符串>' where username='<用户名>';
```

完整操作和密码示例见 [Hue FAQ](/uhadoop/user/hue)。修改后使用新密码登录 Hue。

## Spark Notebook 提示 Livy Spark Server 未运行

Hue 首页或 Notebook 页面提示 `The app won't work without a running Livy Spark Server`。Hue 的 Spark 功能集成在 notebook 模块中，Spark 任务依赖 master1 上的 `livyserver`。确认 Livy 服务正在运行；如果服务脚本尚未安装，可以按以下步骤配置。

在 master1 节点执行以下命令开启 Livy 服务。

```bash
cp /home/hadoop/hue/dependentpackages/livyserver /etc/init.d/
chmod u+x /etc/init.d/livyserver
echo "LivyServer##livyserver" >> /etc/default/process
sed -i "s/$/#LivyServer#livy/g" /etc/default/services
```

## master 节点残留多个 LivyServer 进程

LivyServer 使用 Spark 集群模式提交任务后，新开的窗口不会自行终止，需要手动 kill。将以下脚本保存到 `/etc/cron.hourly` 目录并赋予可执行权限，可以自动清理启动超过一小时的任务提交进程。

```bash
#!/bin/bash
ppid=`ps axu | grep livy.server.port | grep -v "grep" | awk '{ print  $2}'`
pids=`ps -elf | grep -v "grep" | grep $ppid | awk '{print \$4}'`
NOW=`date +"%s"`
echo now $NOW
for i in $pids
do
if [ $ppid -ne $i ]
then
        echo $i
  JIFFIES=`cat /proc/${i}/stat | cut -d" " -f22`
  UPTIME=`grep btime /proc/stat | cut -d" " -f2`
  START_SEC=$(( $UPTIME + $JIFFIES / $(getconf CLK_TCK)))
  LAST=$(( $NOW - $START_SEC))
  if [ $LAST -gt 3600 ]
  then
        echo $i last $LAST
        kill -9 $i
  fi
fi
done
```

脚本会强制结束匹配到的旧进程，配置前确认脚本匹配的进程范围。

## Hue Web UI 无法访问

确认 master1 的 `8888` 端口已开放，访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。在 master1 上执行 `service hue status` 查看 Hue 服务状态；服务异常时执行 `service hue restart` 并查看 `/var/log/hue` 日志。Hue 的 HTTP 端口在 `/home/hadoop/hue/desktop/conf/hue.ini` 的 `http_port` 配置项中设置，修改配置后需要重启 Hue 服务。

## 相关页面

- 访问登录、集成组件和账号说明见[Hue 使用说明](/uhadoop/developer/hue/overview)。
- 登录、文件浏览、Hive SQL、Spark Notebook 和用户管理见[Hue 基础使用](/uhadoop/developer/hue/basic)。
- Oozie 工作流、Livy 集成和服务运维见[Hue 高阶使用](/uhadoop/developer/hue/advanced)。
- 日常使用建议见[Hue 最佳实践](/uhadoop/developer/hue/best-practices)。
- 更多用户侧问题见 [Hue FAQ](/uhadoop/user/hue)。
- Hive 连接和常见问题见[Hive 基础使用](/uhadoop/developer/hive/basic)和[Hive 常见问题](/uhadoop/developer/hive/faq)。
- WebUI 访问见[服务WebUI接入指南](/uhadoop/developer/webui)，集群故障排查见[故障排查](/uhadoop/user/troubleshooting)。
