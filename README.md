# 概览


* 产品简介
    * [什么是UHadoop](/uhadoop/introduction/concept)
    * [产品架构](/uhadoop/introduction/architecture)
    * [产品优势](/uhadoop/introduction/advantages)
* 操作指南
    * 集群管理
        * [集群创建](/uhadoop/guide/instance/create)
        * [集群列表](/uhadoop/guide/instance/list)
        * [集群概览](/uhadoop/guide/instance/detail)
        * [数据均衡](/uhadoop/guide/instance/balance)
        * [集群访问](/uhadoop/guide/instance/client)
        * [元数据管理](/uhadoop/guide/instance/metadb)
        * [集群删除](/uhadoop/guide/instance/delete)
        * [多可用区部署](/uhadoop/guide/instance/cross_zone)
    * [服务管理](/uhadoop/guide/service/index)
    * [Yarn Application跟踪](/uhadoop/guide/application/index)
    * [Yarn 队列管理](/uhadoop/guide/queue/index)
    * 节点管理
        * [节点列表](/uhadoop/guide/node/list)
        * [节点操作](/uhadoop/guide/node/operation)
    * [客户端管理](/uhadoop/guide/client/index)
    * [自动伸缩](/uhadoop/guide/auto_scaling/index)
    * [监控告警](/uhadoop/guide/monitor/index)
    * [操作日志](/uhadoop/guide/logs/operation)
* 开发指南
    * [集群访问](/uhadoop/developer/access)
    * [服务WebUI接入指南](/uhadoop/developer/webui)
    * 组件使用
        * HDFS
            * [HDFS 服务概览](/uhadoop/developer/hdfs/overview)
            * [HDFS 命令参考](/uhadoop/developer/hdfs/commands)
            * [HDFS 数据访问接口](/uhadoop/developer/hdfs/api)
            * [HDFS 运维管理](/uhadoop/developer/hdfs/operations)
        * YARN
            * [YARN 服务概览](/uhadoop/developer/yarn/overview)
            * [YARN 资源与队列](/uhadoop/developer/yarn/resources)
            * [YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)
            * [YARN 运维管理](/uhadoop/developer/yarn/operations)
        * Hive
            * [Hive 服务概览](/uhadoop/developer/hive/overview)
            * [Hive 连接与 SQL 操作](/uhadoop/developer/hive/connect)
            * [Hive 开发与扩展](/uhadoop/developer/hive/develop)
            * [Hive 运维管理](/uhadoop/developer/hive/operations)
        * [Sentry使用指南](/uhadoop/developer/sentrydev)
        * [HBase开发指南](/uhadoop/developer/hbasedev)
        * Spark
            * [Spark 服务概览](/uhadoop/developer/spark/overview)
            * [Spark 作业提交](/uhadoop/developer/spark/jobs)
            * [Spark 交互式开发与 Hive 访问](/uhadoop/developer/spark/interactive)
            * [Spark 运维与调优](/uhadoop/developer/spark/operations)
        * Hue
            * [Hue 服务概览](/uhadoop/developer/hue/overview)
            * [Hue 基本使用](/uhadoop/developer/hue/usage)
            * [Hue 用户与运维](/uhadoop/developer/hue/operations)
        * [Sqoop开发指南](/uhadoop/developer/sqoopdev)
        * [Sqoop2开发指南](/uhadoop/developer/sqoop2dev)
        * DolphinScheduler
            * [DolphinScheduler 服务概览](/uhadoop/developer/dolphinscheduler/overview)
            * [DolphinScheduler 工作流与任务](/uhadoop/developer/dolphinscheduler/workflow)
            * [DolphinScheduler 运维管理](/uhadoop/developer/dolphinscheduler/operations)
        * Airflow
            * [Airflow 服务概览](/uhadoop/developer/airflow/overview)
            * [Airflow DAG 开发与部署](/uhadoop/developer/airflow/dag)
            * [Airflow 运维管理](/uhadoop/developer/airflow/operations)
        * DataX
            * [DataX 服务概览](/uhadoop/developer/datax/overview)
            * [DataX 作业配置与执行](/uhadoop/developer/datax/job)
            * [DataX 与调度集成](/uhadoop/developer/datax/integration)
        * [Oozie开发指南](/uhadoop/developer/ooziedev)
        * [Python开发指南](/uhadoop/developer/pythondev)
        * [Presto开发指南](/uhadoop/developer/prestodev)
        * [Phoenix开发指南](/uhadoop/developer/phoenixdev)
        * [Zeppelin开发指南](/uhadoop/developer/zeppelindev)
        * [Flink开发指南](/uhadoop/developer/flink)
        * [StreamPark开发指南](/uhadoop/developer/streampark)
        * [US3接入指南](/uhadoop/developer/us3)
        * [Spark on GPU开发指南](/uhadoop/developer/spark_on_gpu)
        * StarRocks开发指南
            * [产品简介](/uhadoop/developer/starrocksdev/starrocks_introduce.md)
            * [如何创建](/uhadoop/developer/starrocksdev/starrocks_create.md)
            * [基础使用指南](/uhadoop/developer/starrocksdev/starrocks_guide.md)
            * 数据导入
                * [Broker Load](/uhadoop/developer/starrocksdev/brokerload.md)
                * [Stream Load](/uhadoop/developer/starrocksdev/streamload.md)
                * [Spark Connector](/uhadoop/developer/starrocksdev/sparkconnector.md)
                * [Kafka Connector](/uhadoop/developer/starrocksdev/kafkaconnector.md)
                * [Flink Connector](/uhadoop/developer/starrocksdev/flinkconnector.md)
                * [Insert Into](/uhadoop/developer/starrocksdev/insertinto.md)
            * 数据分析
                * [Hive 数据源](/uhadoop/developer/starrocksdev/hive.md)
                * [Iceberg 数据源](/uhadoop/developer/starrocksdev/iceberg.md)
                * [Hudi 数据源](/uhadoop/developer/starrocksdev/hudi.md)
                * [US3 数据源](/uhadoop/developer/starrocksdev/us3.md)
                * [內表数据源](/uhadoop/developer/starrocksdev/default_catalog.md)
            * 迁移方案
                * [OpenSearch to StarRocks](/uhadoop/developer/starrocksdev/openSearch_to_sr.md)
* [端口配置](/uhadoop/port)
* FAQs
    * [故障排查](/uhadoop/user/troubleshooting)
    * [集群使用](/uhadoop/user/general)
    * [Hadoop](/uhadoop/user/hadoop)
    * [Hive](/uhadoop/user/hive)
    * [HBase](/uhadoop/user/hbase)
    * [Hue](/uhadoop/user/hue)
    * [Spark](/uhadoop/user/spark)
    * [Flink](/uhadoop/user/flink)
    * [Python](/uhadoop/user/python)
    * [常见任务ERROR](/uhadoop/user/error)
* [产品价格](/uhadoop/price)
