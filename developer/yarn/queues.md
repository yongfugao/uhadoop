# YARN队列管理

YARN 队列在控制台管理，入口见[Yarn 队列管理](/uhadoop/guide/queue/index)。进入**Yarn 队列管理**页面可以查看队列列表，点击**队列配置**后创建、修改或删除队列。

## 队列名称规则

队列名称只能输入字母或数字，且首位必须是字母。新建队列后系统提供默认配置，可以在队列配置页面修改。

## 队列变更对服务的影响

首次配置队列或删除队列时，系统会重启 YARN ResourceManager 服务。执行队列变更前确认运行中的应用状态，安排在业务低峰期操作。

队列资源分配和规整化规则见[YARN资源配置](/uhadoop/developer/yarn/resources)，调度器选择见[YARN调度器](/uhadoop/developer/yarn/scheduler)。

## 相关页面

- [YARN概述](/uhadoop/developer/yarn/overview)介绍角色、端口和作业查看。
- [YARN资源配置](/uhadoop/developer/yarn/resources)介绍资源分配、规整化和参数修改。
- [YARN调度器](/uhadoop/developer/yarn/scheduler)介绍调度器类型和规整化因子。
- [YARN高可用特性使用指南](/uhadoop/developer/yarn/ha)介绍 ResourceManager HA 和服务重启。
- [YARN常见问题](/uhadoop/developer/yarn/faq)汇总常见问题。
- [Yarn 队列管理](/uhadoop/guide/queue/index)提供控制台队列管理入口。
