# Airflow 最佳实践

本文总结 Airflow DAG 开发和运维中的建议。编写和部署方法见[Airflow 快速开始](/uhadoop/developer/airflow/quick-start)，运维操作见[Airflow 高阶使用](/uhadoop/developer/airflow/advanced)。

## DAG 开发

- 任务应具有幂等性，重复执行时不会产生重复数据或错误结果。
- 避免在 DAG 解析阶段执行耗时操作，不要在 Scheduler 中做重型计算。
- 任务由 LocalExecutor 在 master1 上执行。重计算任务考虑 master1 的资源限制，优先提交到 YARN 或其他集群计算组件，提交方法见[YARN概述](/uhadoop/developer/yarn/overview)。
- DAG 或任务需要的 Python 依赖安装到 `/home/hadoop/.conda/envs/airflow-2.10.5` conda 环境中。
- 在任务中输出关键日志，便于在 Web UI 和日志目录中排查问题。DataX 等外部命令的日志也需要保留。
- 使用 DataX 同步数据时，先进入 `/home/hadoop/conf` 再执行命令。Airflow 调度 DataX 的 DAG 示例见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)，DataX 作业配置见[DataX 基础使用](/uhadoop/developer/datax/basic)。

## 调度上线

部署 DAG 后先执行 `airflow dags list-import-errors` 和 `airflow dags test` 验证 DAG 加载与任务执行，再按需要配置定时调度。手动触发的 DAG 保持 `schedule=None`，定时调度使用 cron 表达式或 `@daily`，并设置 `catchup=False` 避免首次启用时补跑历史调度。

命令行触发已暂停的 DAG 前，先执行 `airflow dags unpause <dag_id>`。

## 运维

修改 `airflow.cfg` 或 `webserver_config.py` 后重启对应服务。服务异常时查看 `/var/log/airflow` 中的 `webserver.log` 和 `scheduler.log`。升级或修改配置前备份 master1 本地 MySQL 元数据库，并控制备份文件和连接配置的权限。重置用户密码时不要将密码写入文档、脚本或代码仓库。

任务失败时先查看 Web UI 中的任务日志和 Scheduler 日志，再按[Airflow 常见问题](/uhadoop/developer/airflow/faq)检查依赖、权限和 master1 资源。

## 相关页面

- 服务角色、部署拓扑和访问方式见[Airflow概述](/uhadoop/developer/airflow/overview)。
- DAG 编写、部署和测试见[Airflow 快速开始](/uhadoop/developer/airflow/quick-start)。
- 服务管理、日志和用户管理见[Airflow 高阶使用](/uhadoop/developer/airflow/advanced)。
- 常见问题见[Airflow 常见问题](/uhadoop/developer/airflow/faq)。
- DataX 调度集成见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)。
- YARN 作业查看见[YARN概述](/uhadoop/developer/yarn/overview)，HDFS 操作见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)。
- 控制台服务管理见[服务管理](/uhadoop/guide/service/index)。
