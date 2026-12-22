# HDFS 命令参考

`hadoop fs` 和 `hdfs dfs` 功能等价，两者可以互换。本文命令以 `hadoop` 用户在 Master 或 Client 节点上执行。命令中的 HDFS 路径基于集群默认文件系统 `hdfs://Ucluster`。

查看子命令的帮助信息使用 `hadoop fs -help <command>`，例如 `hadoop fs -help put`。

## 查看目录与空间

以下命令用于查看目录内容和空间使用情况。

- `hadoop fs -ls /` 列出根目录内容。
- `hadoop fs -ls -R /tmp` 递归列出目录及其子目录内容。
- `hadoop fs -du -h /tmp` 查看文件或目录占用的 HDFS 空间，`-h` 以易读单位显示。
- `hadoop fs -df -h /` 查看文件系统容量、已用空间和剩余空间。

## 创建目录

`hadoop fs -mkdir -p /tmp/uhadoop_doc_verify` 创建目录。`-p` 会一并创建不存在的父目录，目录已存在时不报错。

## 上传与下载文件

上传文件使用 `hadoop fs -put`，下载文件使用 `hadoop fs -get`。

```bash
hadoop fs -put local.txt /tmp/uhadoop_doc_verify/local.txt
hadoop fs -get /tmp/uhadoop_doc_verify/local.txt ./local.txt
```

`-copyFromLocal` 与 `-put` 作用相同。`-moveFromLocal` 在上传完成后删除本地源文件。`-copyToLocal` 与 `-get` 作用相同。

## 查看与追加文件内容

以下命令用于查看文件内容和追加文件内容。

- `hadoop fs -cat /tmp/uhadoop_doc_verify/local.txt` 输出完整文件内容。
- `hadoop fs -tail /tmp/uhadoop_doc_verify/local.txt` 输出文件末尾内容。
- `hadoop fs -appendToFile append.txt /tmp/uhadoop_doc_verify/local.txt` 将本地文件内容追加到 HDFS 文件末尾。

## 复制与移动文件

以下命令在 HDFS 内复制、移动或重命名文件。

- `hadoop fs -cp /tmp/uhadoop_doc_verify/local.txt /tmp/uhadoop_doc_verify/local_copy.txt` 复制文件。
- `hadoop fs -mv /tmp/uhadoop_doc_verify/local_copy.txt /tmp/uhadoop_doc_verify/moved.txt` 移动或重命名文件。

## 管理权限

以下命令用于修改 HDFS 文件和目录的权限及所有者。

- `hadoop fs -chmod 755 /tmp/uhadoop_doc_verify` 修改目录权限。
- `hadoop fs -chown hadoop:hadoop /tmp/uhadoop_doc_verify/local.txt` 修改文件所有者和所属组。

## 删除文件

`hadoop fs -rm -r /tmp/uhadoop_doc_verify` 删除目录及其中内容。不带 `-skipTrash` 时，删除的文件会先移入回收站，回收站机制见[HDFS 运维管理](/uhadoop/developer/hdfs/operations)。

`hadoop fs -rm -skipTrash -r /tmp/uhadoop_doc_verify` 直接删除目录，不进入回收站。

## 修改副本数

`hadoop fs -setrep -w 2 /tmp/uhadoop_doc_verify/local.txt` 将文件副本数设为 2。`-w` 等待副本数达到目标值后返回。集群默认副本数为 3。

## 完整示例

以下命令在 `hadoop` 用户下执行，依次完成目录创建、上传、追加、查看、下载和删除。

```bash
echo "hello uhadoop" > demo.txt
echo "append line" > append.txt
hadoop fs -mkdir -p /tmp/demo
hadoop fs -put demo.txt /tmp/demo/demo.txt
hadoop fs -appendToFile append.txt /tmp/demo/demo.txt
hadoop fs -ls /tmp/demo
hadoop fs -cat /tmp/demo/demo.txt
hadoop fs -du -h /tmp/demo
hadoop fs -get /tmp/demo/demo.txt ./demo_download.txt
hadoop fs -rm -skipTrash -r /tmp/demo
```

## 相关页面

以下页面提供更多操作说明。

- REST 接口和客户端程序访问见[HDFS 数据访问接口](/uhadoop/developer/hdfs/api)。
- 服务重启、健康检查与数据均衡见[HDFS 运维管理](/uhadoop/developer/hdfs/operations)。
- 常见问题见 [Hadoop FAQ](/uhadoop/user/hadoop)。
