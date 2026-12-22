# DataX 作业配置与执行

本文介绍 DataX 202303 的作业 JSON 配置、运行方法和常见错误处理。DataX 以 `hadoop` 用户执行，主程序为 `/home/hadoop/datax/bin/datax.py`。文中 `uhadoop-******-master1` 表示 master1 节点的主机名，`******` 为实际集群标识。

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
      "speed": {
        "channel": 1
      },
      "errorLimit": {
        "record": 0,
        "percentage": 0.02
      }
    },
    "content": [
      {
        "reader": {
          "name": "streamreader",
          "parameter": {
            "column": [
              {
                "value": "uhadoop",
                "type": "string"
              },
              {
                "value": "master1",
                "type": "string"
              }
            ],
            "sliceRecordCount": 2
          }
        },
        "writer": {
          "name": "streamwriter",
          "parameter": {
            "encoding": "utf-8",
            "print": true
          }
        }
      }
    ]
  }
}
```

`streamreader` 的 `column` 定义每列的值和类型，`sliceRecordCount` 控制生成记录的数量。`streamwriter` 的 `encoding` 指定编码，`print` 为 `true` 时把记录输出到标准输出。

将配置保存为作业文件，例如 `/home/hadoop/datax/job/stream_job.json`，然后执行以下命令。

```bash
python /home/hadoop/datax/bin/datax.py /home/hadoop/datax/job/stream_job.json
```

执行成功后，输出包含记录统计和 `读写失败总数: 0`。

## 写入 HDFS 示例

以下配置演示从 `streamreader` 生成 2 条记录并写入 `hdfswriter`。HDFS 写入插件要求目标目录已经存在，目录不存在时会报 `HdfsWriter-02` 和路径不存在错误。

先以 `hadoop` 用户创建目标 HDFS 目录。

```bash
hadoop fs -mkdir -p /tmp/datax_verify
```

将以下配置保存为 `/home/hadoop/datax/job/stream_to_hdfs.json`。

```json
{
  "job": {
    "setting": {
      "speed": {
        "channel": 1
      },
      "errorLimit": {
        "record": 0,
        "percentage": 0.02
      }
    },
    "content": [
      {
        "reader": {
          "name": "streamreader",
          "parameter": {
            "column": [
              {
                "value": "uhadoop",
                "type": "string"
              },
              {
                "value": "master1",
                "type": "string"
              }
            ],
            "sliceRecordCount": 2
          }
        },
        "writer": {
          "name": "hdfswriter",
          "parameter": {
            "defaultFS": "hdfs://Ucluster",
            "fileType": "text",
            "path": "/tmp/datax_verify",
            "fileName": "verify.txt",
            "column": [
              {
                "name": "cluster",
                "type": "string"
              },
              {
                "name": "node",
                "type": "string"
              }
            ],
            "writeMode": "truncate",
            "fieldDelimiter": "\t",
            "compress": ""
          }
        }
      }
    ]
  }
}
```

HDFS 写入模板位于 `/home/hadoop/datax/plugin/writer/hdfswriter/plugin_job_template.json`，示例使用其中的 `defaultFS`、`fileType`、`path`、`fileName`、`column`、`writeMode`、`fieldDelimiter` 和 `compress` 字段。

涉及 HDFS 的作业需要先进入 `/home/hadoop/conf` 再执行。DataX 的 classpath 为 `$DATAX_HOME/lib/*:.`，当前目录包含 `core-site.xml` 和 `hdfs-site.xml`，DataX 可以解析 `hdfs://Ucluster`。从其他目录执行时可能出现 `UnknownHostException: Ucluster`。

```bash
cd /home/hadoop/conf
python /home/hadoop/datax/bin/datax.py /home/hadoop/datax/job/stream_to_hdfs.json
```

执行完成后，任务汇总显示读取 2 条记录，读写失败总数为 0。`hdfswriter` 会在 `fileName` 后追加生成的 `__<uuid>` 后缀，实际写入的文件名为 `verify.txt__<uuid>`，位于 `/tmp/datax_verify` 目录。查看生成的文件并清理测试目录。

```bash
hadoop fs -ls /tmp/datax_verify
hadoop fs -rm -r /tmp/datax_verify
```

## 关系型数据库与 Hive 同步

关系型数据库使用 JDBC 读取或写入插件，例如 `mysqlreader`、`mysqlwriter`、`oraclereader` 和 `oraclewriter`。Hive 表的数据存储在 HDFS 上，可以使用 `hdfsreader` 读取表在 HDFS 上的目录，或使用 `hdfswriter` 写入表目录。

以下模板从 MySQL 读取表数据并写入 HDFS。将占位符 `<用户名>`、`<密码>`、`<MySQL主机>`、`<数据库>` 和表名替换为实际值。目标 HDFS 目录需要提前创建。

```json
{
  "job": {
    "setting": {
      "speed": {
        "channel": 1
      },
      "errorLimit": {
        "record": 0,
        "percentage": 0.02
      }
    },
    "content": [
      {
        "reader": {
          "name": "mysqlreader",
          "parameter": {
            "username": "<用户名>",
            "password": "<密码>",
            "column": [
              "id",
              "name"
            ],
            "where": "id > 0",
            "connection": [
              {
                "table": [
                  "example_table"
                ],
                "jdbcUrl": [
                  "jdbc:mysql://<MySQL主机>:3306/<数据库>"
                ]
              }
            ]
          }
        },
        "writer": {
          "name": "hdfswriter",
          "parameter": {
            "defaultFS": "hdfs://Ucluster",
            "fileType": "text",
            "path": "/tmp/datax_mysql_to_hdfs",
            "fileName": "example_table.txt",
            "column": [
              {
                "name": "id",
                "type": "bigint"
              },
              {
                "name": "name",
                "type": "string"
              }
            ],
            "writeMode": "append",
            "fieldDelimiter": "\t",
            "compress": ""
          }
        }
      }
    ]
  }
}
```

运行前创建目标 HDFS 目录，然后从 `/home/hadoop/conf` 执行作业。

```bash
hadoop fs -mkdir -p /tmp/datax_mysql_to_hdfs
cd /home/hadoop/conf
python /home/hadoop/datax/bin/datax.py /home/hadoop/datax/job/mysql_to_hdfs.json
```

执行完成后按需清理测试目录。

```bash
hadoop fs -rm -r /tmp/datax_mysql_to_hdfs
```

作业文件中的数据库密码不要写入文档或代码仓库。查看和修改作业文件时注意权限控制。

## 执行命令与参数

基本运行命令如下。涉及 HDFS 的作业先从 `/home/hadoop/conf` 执行。

```bash
python /home/hadoop/datax/bin/datax.py <作业文件>
```

`--help` 列出的常用参数如下。

| 参数 | 说明 |
| --- | --- |
| `-j/--jvm` | 设置 JVM 参数，例如调整堆内存 |
| `--jobid` | 指定任务 ID |
| `-m/--mode` | 指定运行模式 |
| `-p/--params` | 传入作业变量 |
| `-r/--reader` | 使用读取插件模板 |
| `-w/--writer` | 使用写入插件模板 |

查看帮助的命令为 `python /home/hadoop/datax/bin/datax.py --help`。

## 运行结果与日志

DataX 正常完成时，标准输出包含任务汇总，包括读取记录数、写入记录数、读写失败总数和平均流量。`读写失败总数: 0` 表示没有读写失败记录。命令退出码为 0 表示任务成功结束。超过 `errorLimit` 限制或发生运行错误时，任务失败并返回非 0 退出码。

DataX 日志写入安装目录下的 `log/<YYYY-MM-DD>/`，当前路径为 `/home/hadoop/datax/log/<YYYY-MM-DD>/`。

## 常见错误

| 现象 | 原因与处理 |
| --- | --- |
| `UnknownHostException: Ucluster` | 执行目录不在 `/home/hadoop/conf`，DataX 找不到 Hadoop 配置。先进入 `/home/hadoop/conf` 目录再执行，或将 Hadoop 配置文件加入 DataX classpath。 |
| `HdfsWriter-02` 提示目标路径不存在 | HDFS 写入前目标目录必须存在。执行 `hadoop fs -mkdir -p <目录>` 创建目录。 |
| Python 版本或启动错误 | 集群的 `python` 命令为 Python 2.7.5，DataX 使用该运行时。执行 `python --version` 检查版本，确认命令使用集群的 Python 2.7.5 环境。 |
| 内存不足或 OOM | 调整 JVM 堆内存。`conf/core.json` 中的 JVM 参数为 `-Xms1G -Xmx1G`，可以使用 `-j/--jvm` 参数覆盖，或修改 `conf/core.json` 中的参数后重试。同时检查 `channel` 并发设置。 |

## 相关页面

以下页面提供 DataX 及相关组件的说明。

- 版本、安装路径与插件列表见[DataX 服务概览](/uhadoop/developer/datax/overview)。
- Airflow 和 DolphinScheduler 调度 DataX 的示例见[DataX 与调度集成](/uhadoop/developer/datax/integration)。
- HDFS 文件操作见[HDFS 命令参考](/uhadoop/developer/hdfs/commands)，HDFS 服务说明见[HDFS 服务概览](/uhadoop/developer/hdfs/overview)。
- Hive 服务说明见[Hive 服务概览](/uhadoop/developer/hive/overview)，YARN 作业查看见[YARN 作业运行与查看](/uhadoop/developer/yarn/jobs)。
- 常见问题见[集群使用](/uhadoop/user/general)和[故障排查](/uhadoop/user/troubleshooting)。
