# DataX 高阶使用

本文介绍 DataX 写入 HDFS、MySQL 到 HDFS、HDFS 到 MySQL 的示例，以及执行参数和性能调优建议。涉及 HDFS 的作业需要从 `/home/hadoop/conf` 目录执行。

## 写入 HDFS 示例

以下配置使用 `streamreader` 生成 2 条记录并写入 `hdfswriter`。HDFS 写入插件要求目标目录已经存在，目录不存在时会报 `HdfsWriter-02` 和路径不存在错误。

先以 `hadoop` 用户创建目标 HDFS 目录。

```bash
hadoop fs -mkdir -p /tmp/datax_verify
```

将以下配置保存为 `/home/hadoop/datax/job/stream_to_hdfs.json`。

```json
{
  "job": {
    "setting": { "speed": { "channel": 1 }, "errorLimit": { "record": 0, "percentage": 0.02 } },
    "content": [{
      "reader": { "name": "streamreader", "parameter": {
        "column": [{ "value": "uhadoop", "type": "string" }, { "value": "master1", "type": "string" }],
        "sliceRecordCount": 2
      } },
      "writer": { "name": "hdfswriter", "parameter": {
        "defaultFS": "hdfs://Ucluster", "fileType": "text", "path": "/tmp/datax_verify", "fileName": "verify.txt",
        "column": [{ "name": "cluster", "type": "string" }, { "name": "node", "type": "string" }],
        "writeMode": "truncate", "fieldDelimiter": "\t", "compress": ""
      } }
    }]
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

## MySQL 到 HDFS 模板

关系型数据库使用 JDBC 插件，例如 `mysqlreader`、`mysqlwriter`、`oraclereader` 和 `oraclewriter`。Hive 表的数据存储在 HDFS 上，可以使用 `hdfsreader` 读取表目录，或使用 `hdfswriter` 写入表目录。

以下模板从 MySQL 读取表数据并写入 HDFS。将占位符 `<用户名>`、`<密码>`、`<MySQL主机>`、`<数据库>` 和表名替换为实际值，并提前创建目标 HDFS 目录。

```json
{
  "job": {
    "setting": { "speed": { "channel": 1 }, "errorLimit": { "record": 0, "percentage": 0.02 } },
    "content": [{
      "reader": { "name": "mysqlreader", "parameter": {
        "username": "<用户名>", "password": "<密码>", "column": ["id", "name"], "where": "id > 0",
        "connection": [{ "table": ["example_table"], "jdbcUrl": ["jdbc:mysql://<MySQL主机>:3306/<数据库>"] }]
      } },
      "writer": { "name": "hdfswriter", "parameter": {
        "defaultFS": "hdfs://Ucluster", "fileType": "text", "path": "/tmp/datax_mysql_to_hdfs", "fileName": "example_table.txt",
        "column": [{ "name": "id", "type": "bigint" }, { "name": "name", "type": "string" }],
        "writeMode": "append", "fieldDelimiter": "\t", "compress": ""
      } }
    }]
  }
}
```

运行前创建目标 HDFS 目录，然后从 `/home/hadoop/conf` 执行作业。

```bash
hadoop fs -mkdir -p /tmp/datax_mysql_to_hdfs
cd /home/hadoop/conf
python /home/hadoop/datax/bin/datax.py /home/hadoop/datax/job/mysql_to_hdfs.json
```

执行完成后按需清理测试目录，命令为 `hadoop fs -rm -r /tmp/datax_mysql_to_hdfs`。作业文件中的数据库密码不要写入文档或代码仓库。查看和修改作业文件时注意权限控制。

## HDFS 到 MySQL 模板

以下模板从 HDFS 文本文件读取数据并写入 MySQL。提前创建目标 HDFS 文件、MySQL 数据库和目标表，并将占位符替换为实际值。`password` 为必填参数，不能为空。

```json
{
  "job": {
    "setting": { "speed": { "channel": 1 }, "errorLimit": { "record": 0, "percentage": 0.02 } },
    "content": [{
      "reader": { "name": "hdfsreader", "parameter": {
        "defaultFS": "hdfs://Ucluster",
        "fileType": "text",
        "path": "/tmp/datax_hdfs_to_mysql/people.txt",
        "encoding": "UTF-8",
        "fieldDelimiter": "\t",
        "column": [{ "index": 0, "type": "long" }, { "index": 1, "type": "string" }]
      } },
      "writer": { "name": "mysqlwriter", "parameter": {
        "username": "<用户名>", "password": "<密码>", "writeMode": "insert",
        "column": ["id", "name"],
        "batchSize": 1,
        "connection": [{
          "jdbcUrl": "jdbc:mysql://<MySQL主机>:3306/<数据库>?useSSL=false&characterEncoding=UTF-8",
          "table": ["<表名>"]
        }]
      } }
    }]
  }
}
```

`hdfsreader` 的 `column` 使用 `index` 指定读取 HDFS 文件中的列，`type` 指定数据类型；`mysqlwriter` 的 `column` 列出目标表的写入列，列名需要与目标表一致。保存为例如 `/home/hadoop/datax/job/hdfs_to_mysql.json`，在 `/home/hadoop/conf` 目录执行。

```bash
cd /home/hadoop/conf
python /home/hadoop/datax/bin/datax.py /home/hadoop/datax/job/hdfs_to_mysql.json
```

作业文件包含数据库密码，注意文件权限，不要写入文档或代码仓库。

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

## 性能调优

- `setting.speed.channel` 控制并发通道数，适当增加可以提高吞吐，但会增加源端、目标端和网络压力，先用小任务验证目标端连接数和写入能力。
- MySQL 读取任务可以配置 `splitPk` 按主键切分数据，使用 `where` 过滤无效数据；写入 HDFS 时控制目录和文件大小，避免生成大量小文件。
- `errorLimit.record` 和 `errorLimit.percentage` 控制可容忍的错误数，正式任务建议设置为 0，避免数据异常未被发现。
- 数据量大时同时调整 JVM 堆内存和 `channel`，JVM 参数可以通过 `-j` 或 `conf/core.json` 修改；内存不足时的处理见[DataX 常见问题](/uhadoop/developer/datax/faq)。

## 相关页面

- 版本、运行环境和插件见[DataX概述](/uhadoop/developer/datax/overview)。
- 作业结构、验证示例和结果查看见[DataX 基础使用](/uhadoop/developer/datax/basic)。
- Airflow 和 DolphinScheduler 调度 DataX 的方法见[DataX 最佳实践](/uhadoop/developer/datax/best-practices)。
- 常见错误处理见[DataX 常见问题](/uhadoop/developer/datax/faq)。
- HDFS 文件和命令见[HDFS 基础使用](/uhadoop/developer/hdfs/basic)，HDFS 服务说明见[HDFS概述](/uhadoop/developer/hdfs/overview)。
- Hive 服务说明见[Hive概述](/uhadoop/developer/hive/overview)，YARN 作业查看见[YARN概述](/uhadoop/developer/yarn/overview)。
- 集群使用说明见[集群使用](/uhadoop/user/general)，故障排查见[故障排查](/uhadoop/user/troubleshooting)。
