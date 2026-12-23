# DolphinScheduler概述

DolphinScheduler 是可视化的工作流调度系统。UHadoop 集群在 master1 节点部署 DolphinScheduler 3.1.9，用于定义工作流、编排任务依赖、配置定时调度和查看任务实例。

## 部署拓扑

DolphinScheduler 安装目录为 `/home/dolphinscheduler/dolphinscheduler`，进程用户为 `dolphinscheduler`。主要角色如下。

- API Server：部署在 master1，端口 12345，提供 HTTP 接口和 Web UI，上下文路径为 `/dolphinscheduler/`。
- Master Server：部署在 master1，端口 5678，负责工作流调度和任务分配。
- Worker Server：部署在 Core 节点，端口 1234，执行任务并向 ZooKeeper 注册。
- Alert Server：部署节点以实际为准，端口 50052，用于告警。
- 元数据与资源：元数据保存在 master1 的 MySQL 数据库 `dolphinscheduler`，资源文件存储在 HDFS 的 `/dolphinscheduler` 目录。

## 访问与登录

Web UI 地址为 `http://<master1>:12345/dolphinscheduler/ui/`，其中 `<master1>` 为 master1 节点地址。访问前需要放通 master1 的 12345 端口或通过 EIP 访问，方法见[服务WebUI接入指南](/uhadoop/developer/webui)。

管理员账号为 `admin`，初始密码为集群密码，以实际部署为准，首次登录后建议修改密码。API Server 健康检查地址为 `http://<master1>:12345/dolphinscheduler/actuator/health`，返回结果包含 `"status":"UP"` 表示服务正常。安装路径、配置文件和日志目录见[DolphinScheduler 配置指引](/uhadoop/developer/dolphinscheduler/configuration-guide)。

## 相关页面

- [DolphinScheduler 快速开始](/uhadoop/developer/dolphinscheduler/quick-start)介绍项目、工作流和任务配置。
- [DolphinScheduler 集成示例](/uhadoop/developer/dolphinscheduler/integration-example)介绍 Shell 任务调用 DataX 和 Spark 作业。
- [DolphinScheduler 配置指引](/uhadoop/developer/dolphinscheduler/configuration-guide)介绍安装路径、配置文件和运维配置。
- [DolphinScheduler 最佳实践](/uhadoop/developer/dolphinscheduler/best-practices)介绍使用建议。
- [DolphinScheduler 常见问题](/uhadoop/developer/dolphinscheduler/faq)汇总常见问题和处理方法。
- [Airflow概述](/uhadoop/developer/airflow/overview)介绍 Airflow 编排方式。
- [DataX 最佳实践](/uhadoop/developer/datax/best-practices)介绍 DataX 调度集成。
- [HDFS 基础使用](/uhadoop/developer/hdfs/basic)和[YARN概述](/uhadoop/developer/yarn/overview)介绍文件操作和作业查看。
