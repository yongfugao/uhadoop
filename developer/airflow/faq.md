# Airflow 常见问题

本文列出 Airflow 使用中的常见故障和处理方法。更多用户侧问题见[集群使用](/uhadoop/user/general)和[故障排查](/uhadoop/user/troubleshooting)。

## DAG 未显示

确认 DAG 文件位于 `/home/hadoop/airflow/dags` 目录，文件所有者为 `hadoop`，Scheduler 进程可以读取该文件。执行以下命令检查 DAG 加载结果。

```bash
airflow dags list
airflow dags list-import-errors
```

等待 Scheduler 完成解析后再次查看。如果仍然没有显示，检查 `scheduler.log` 中的解析错误和文件权限。Airflow 命令行环境见[Airflow 快速开始](/uhadoop/developer/airflow/quick-start)。

## DAG 导入错误

执行 `airflow dags list-import-errors` 查看错误堆栈。常见原因包括 Python 语法错误、缺少依赖包和导入路径错误。确认 DAG 使用的 Python 依赖已安装到 `/home/hadoop/.conda/envs/airflow-2.10.5` 环境，修正 DAG 文件后等待 Scheduler 重新解析。

## Web UI 无法访问

先确认 master1 的 8999 端口已开放，访问端可以通过 EIP 或防火墙访问该端口。访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

在 master1 上执行 `service airflow-webserver status` 查看服务状态，并检查 `webserver.log`。健康检查地址为 `http://localhost:8999/health`，返回 HTTP 200 表示 Webserver 正常。服务异常时执行 `service airflow-webserver restart`。

## 任务执行失败

在 Web UI 中打开 DAG 运行和任务实例，查看任务日志。也可以在 `/var/log/airflow` 目录中查看对应日志。

检查以下项目。

- 检查任务的 `bash_command` 或 Python 代码是否正确，命令中的路径是否存在。
- 检查任务执行用户和文件权限。Airflow 服务以 `hadoop` 用户运行，LocalExecutor 在 master1 上执行任务。
- 检查外部命令依赖的集群服务状态。提交到 YARN 的作业见[YARN概述](/uhadoop/developer/yarn/overview)，HDFS 状态见[HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)。
- 检查 master1 的内存和 CPU 资源是否充足。任务在 master1 本地执行，资源不足会导致任务失败或等待。

使用 BashOperator 调用 DataX 时，确认命令先进入 `/home/hadoop/conf`，并确认执行用户可以读取作业 JSON 和 Hadoop 配置文件。示例见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)，作业排查见[DataX 常见问题](/uhadoop/developer/datax/faq)。

## 相关页面

- 服务角色、部署拓扑和访问方式见[Airflow概述](/uhadoop/developer/airflow/overview)。
- DAG 编写、部署和测试见[Airflow 快速开始](/uhadoop/developer/airflow/quick-start)。
- 服务管理、日志、配置和用户管理见[Airflow 高阶使用](/uhadoop/developer/airflow/advanced)。
- DAG 开发和运维建议见[Airflow 最佳实践](/uhadoop/developer/airflow/best-practices)。
- Web UI 访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)，集群服务管理见[服务管理](/uhadoop/guide/service/index)。
- 集群使用说明见[集群使用](/uhadoop/user/general)，故障排查见[故障排查](/uhadoop/user/troubleshooting)。
