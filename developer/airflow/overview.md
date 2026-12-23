# Airflow概述

Apache Airflow 是工作流编排和调度平台，通过 DAG 定义任务依赖和调度计划。UHadoop 集群在 master1 节点安装 Airflow 2.10.5，Webserver、Scheduler 和任务执行进程以 `hadoop` 用户运行。文中 `uhadoop-******-master1` 表示 master1 节点的主机名。

## 部署拓扑

Airflow 安装目录为 `/home/hadoop/airflow`，使用 `/home/hadoop/.conda/envs/airflow-2.10.5` conda 环境和 Python 3.10。

- Webserver：部署在 master1，端口 8999，提供 Web 管理界面。
- Scheduler：部署在 master1，解析 DAG 并按调度计划触发任务。
- LocalExecutor：在 master1 本地执行任务。
- 元数据库：master1 本地 MySQL，保存 DAG 运行、任务状态和用户信息。
- DAG 目录：`/home/hadoop/airflow/dags`；日志目录：`/var/log/airflow`。

## 访问与登录

Web UI 地址为 `http://<master1>:8999`，其中 `<master1>` 为 master1 节点地址。访问前需要放通 master1 的 8999 端口或通过 EIP 访问，方法见[服务WebUI接入指南](/uhadoop/developer/webui)。

Webserver 使用 Flask-AppBuilder 数据库认证，管理员用户为 `admin`。管理员密码在集群部署时设置，忘记密码时可在 master1 上重置，方法见[Airflow 高阶使用](/uhadoop/developer/airflow/advanced)。健康检查地址为 `http://localhost:8999/health`，返回 HTTP 200 表示 Webserver 正常。

## 相关页面

- [Airflow 快速开始](/uhadoop/developer/airflow/quick-start)介绍 DAG 编写、部署和测试。
- [Airflow 代码示例](/uhadoop/developer/airflow/code-example)介绍调度和任务依赖示例。
- [Airflow 关键配置](/uhadoop/developer/airflow/key-configuration)介绍 `airflow.cfg` 配置项。
- [Airflow 高阶使用](/uhadoop/developer/airflow/advanced)介绍 DAG 控制流、服务管理、日志和用户管理。
- [Airflow 最佳实践](/uhadoop/developer/airflow/best-practices)介绍 DAG 开发和运维建议。
- [Airflow 常见问题](/uhadoop/developer/airflow/faq)汇总常见问题和处理方法。
- [DataX 最佳实践](/uhadoop/developer/datax/best-practices)介绍 DataX 调度集成。
- [DolphinScheduler概述](/uhadoop/developer/dolphinscheduler/overview)介绍另一种调度方式。
- [服务WebUI接入指南](/uhadoop/developer/webui)介绍 Web 访问方式。
