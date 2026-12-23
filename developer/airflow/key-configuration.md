# Airflow 关键配置

本文介绍 Airflow 2.10.5 的主要配置文件和配置项。Airflow 安装目录为 `/home/hadoop/airflow`，使用 `/home/hadoop/.conda/envs/airflow-2.10.5` conda 环境和 Python 3.10。

## 配置文件

| 文件 | 说明 |
| --- | --- |
| `/home/hadoop/airflow/airflow.cfg` | Airflow 主配置文件 |
| `/home/hadoop/airflow/webserver_config.py` | Webserver 认证配置 |
| `/home/hadoop/airflow/dags/` | DAG 文件目录 |
| `/var/log/airflow` | Webserver、Scheduler 和任务日志目录，软链接到 `/data/.log/airflow` |

`airflow.cfg` 中的主要配置如下。

| 配置项 | 当前值 | 说明 |
| --- | --- | --- |
| `dags_folder` | `/home/hadoop/airflow/dags` | DAG 文件目录 |
| `base_log_folder` | `/var/log/airflow` | 日志目录 |
| `executor` | `LocalExecutor` | 在 master1 本地执行任务 |
| `default_timezone` | `Asia/Shanghai` | 默认时区 |
| `load_examples` | `False` | 不加载示例 DAG |

## 端口与修改方式

Webserver 监听端口为 `8999`，端口设置在 `/etc/init.d/airflow-webserver` 启动脚本中。Airflow 元数据保存在 master1 本地的 MySQL 数据库中，`airflow.cfg` 包含数据库连接配置。

修改 `airflow.cfg` 后重启 Webserver 和 Scheduler，修改 `webserver_config.py` 后重启 Webserver。查看和修改配置文件时注意文件权限，不要将数据库连接信息写入文档或提交到代码仓库。服务管理命令见[Airflow 高阶使用](/uhadoop/developer/airflow/advanced)。

## 相关页面

- [Airflow概述](/uhadoop/developer/airflow/overview)介绍部署拓扑和访问方式。
- [Airflow 快速开始](/uhadoop/developer/airflow/quick-start)介绍 DAG 部署和测试流程。
- [Airflow 代码示例](/uhadoop/developer/airflow/code-example)介绍调度和任务依赖示例。
- [Airflow 高阶使用](/uhadoop/developer/airflow/advanced)介绍服务管理、日志和用户管理。
- [Airflow 最佳实践](/uhadoop/developer/airflow/best-practices)介绍 DAG 开发和运维建议。
- [Airflow 常见问题](/uhadoop/developer/airflow/faq)汇总常见故障处理。
