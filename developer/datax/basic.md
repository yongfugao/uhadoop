# DataX 基础使用

本文介绍 DataX 202303 的作业 JSON 结构、运行方法和结果查看。DataX 以 `hadoop` 用户执行，主程序为 `/home/hadoop/datax/bin/datax.py`。

## 作业 JSON 结构

DataX 作业使用 JSON 描述，顶层对象为 `job`，包含 `setting` 和 `content`。主要字段如下。

| 字段 | 说明 |
| --- | --- |
| `job.setting.speed.channel` | 同步任务的并发通道数 |
| `job.setting.errorLimit.record` | 允许失败的记录数 |
| `job.setting.errorLimit.percentage` | 允许失败的记录比例 |
| `job.content` | 同步任务数组，每项包含 `reader` 和 `writer` |
| `job.content[].reader` | 读取插件，`name` 为插件名，`parameter` 为插件参数 |
| `job.content[].writer` | 写入插件，`name` 为插件名，`parameter` 为插件参数 |

增大 `channel` 会增加源端和目标端的压力，按数据源能力设置。记录失败数量超过 `errorLimit` 限制时，同步任务失败。

## 验证示例

以下配置使用 `streamreader` 生成记录，并写入 `streamwriter` 输出到标准输出。配置用于验证 DataX 运行环境。

```json
{
  "job": {
    "setting": {
      "speed": { "channel": 1 },
      "errorLimit": { "record": 0, "percentage": 0.02 }
    },
    "content": [{
      "reader": {
        "name": "streamreader",
        "parameter": {
          "column": [
            { "value": "uhadoop", "type": "string" },
            { "value": "master1", "type": "string" }
          ],
          "sliceRecordCount": 2
        }
      },
      "writer": {
        "name": "streamwriter",
        "parameter": { "encoding": "utf-8", "print": true }
      }
    }]
  }
}
```

`streamreader` 的 `column` 定义每列的值和类型，`sliceRecordCount` 控制生成记录的数量。`streamwriter` 的 `encoding` 指定编码，`print` 为 `true` 时把记录输出到标准输出。

将配置保存为作业文件，例如 `/home/hadoop/datax/job/stream_job.json`，然后执行以下命令。

```bash
python /home/hadoop/datax/bin/datax.py /home/hadoop/datax/job/stream_job.json
```

## 运行结果与日志

DataX 正常完成时，标准输出包含任务汇总，包括读取记录数、写入记录数、读写失败总数和平均流量。`读写失败总数: 0` 表示没有读写失败记录，命令退出码为 0 表示任务成功结束。超过 `errorLimit` 限制或发生运行错误时，任务失败并返回非 0 退出码。

DataX 日志写入安装目录下的 `log/<YYYY-MM-DD>/`，当前路径为 `/home/hadoop/datax/log/<YYYY-MM-DD>/`。

## 相关页面

- 版本、安装路径、目录和插件列表见[DataX概述](/uhadoop/developer/datax/overview)。
- HDFS 写入示例、MySQL 到 HDFS 模板和运行参数见[DataX 高阶使用](/uhadoop/developer/datax/advanced)。
- Airflow 和 DolphinScheduler 调度 DataX 的方法见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)。
- 常见错误处理见[DataX 常见问题](/uhadoop/developer/datax/faq)。
- HDFS 文件操作见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)，Hive 服务说明见[Hive概述](/uhadoop/developer/hive/overview)。
- 集群使用说明见[集群使用](/uhadoop/user/general)，故障排查见[故障排查](/uhadoop/user/troubleshooting)。
