# HDFS 基础使用

`hadoop fs` 和 `hdfs dfs` 功能等价，两者可以互换。命令以 `hadoop` 用户在 Master 或 Client 节点执行。命令中的 HDFS 路径基于集群默认文件系统 `hdfs://Ucluster`。查看子命令帮助使用 `hadoop fs -help <command>`，例如 `hadoop fs -help put`。

## 访问入口

集群优先通过 Client 节点访问，见[集群访问](/uhadoop/developer/access)。HDFS Web UI 部署在 master1 和 master2 的 50070 端口，访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

## 查看目录与空间

- `hadoop fs -ls /` 列出根目录内容。
- `hadoop fs -ls -R /tmp` 递归列出目录及其子目录内容。
- `hadoop fs -du -h /tmp` 查看文件或目录占用的 HDFS 空间，`-h` 以易读单位显示。
- `hadoop fs -count -h /tmp` 查看目录下的目录数、文件数和字节数，加 `-q` 可以同时显示配额使用情况。
- `hadoop fs -df -h /` 查看文件系统容量、已用空间和剩余空间。
- `hadoop fs -mkdir -p /tmp/demo` 创建目录。`-p` 会一并创建不存在的父目录，目录已存在时不报错。

## 上传与下载文件

上传使用 `hadoop fs -put`，下载使用 `hadoop fs -get`。`-copyFromLocal` 与 `-put` 作用相同，`-copyToLocal` 与 `-get` 作用相同，`-moveFromLocal` 在上传完成后删除本地源文件。

```bash
hadoop fs -put local.txt /tmp/demo/local.txt
hadoop fs -get /tmp/demo/local.txt ./local.txt
```

## 查看、复制与移动文件

- `hadoop fs -cat /tmp/demo/local.txt` 输出完整文件内容。
- `hadoop fs -tail /tmp/demo/local.txt` 输出文件末尾内容。
- `hadoop fs -appendToFile append.txt /tmp/demo/local.txt` 将本地文件内容追加到 HDFS 文件末尾。
- `hadoop fs -cp /tmp/demo/local.txt /tmp/demo/local_copy.txt` 复制文件。
- `hadoop fs -mv /tmp/demo/local_copy.txt /tmp/demo/moved.txt` 移动或重命名文件。

## 管理权限

- `hadoop fs -chmod 755 /tmp/demo` 修改目录权限。
- `hadoop fs -chown hadoop:hadoop /tmp/demo/local.txt` 修改文件所有者和所属组。

## 删除文件与修改副本数

`hadoop fs -rm -r /tmp/demo` 删除目录及其中内容。不带 `-skipTrash` 时，删除的文件会先移入回收站，回收站机制见[HDFS 最佳实践](/uhadoop/developer/hdfs/best-practices)。`hadoop fs -rm -skipTrash -r /tmp/demo` 直接删除目录，不进入回收站。

`hadoop fs -setrep -w 2 /tmp/demo/local.txt` 将文件副本数设为 2。`-w` 等待副本数达到目标值后返回。集群默认副本数为 3。

## 常用示例

以下命令依次完成目录创建、上传、追加、查看、下载和删除。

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

- [HDFS概述](/uhadoop/developer/hdfs/overview)介绍架构和基本概念。
- [HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)介绍服务重启、状态检查和副本调整。
- [HDFS 开发指南](/uhadoop/developer/hdfs/develop)介绍 WebHDFS、HttpFS 和 Java 客户端访问。
- [HDFS 最佳实践](/uhadoop/developer/hdfs/best-practices)介绍数据均衡、回收站和读写注意事项。
- [HDFS 常见问题](/uhadoop/developer/hdfs/faq)汇总常见问题。
- [Hadoop FAQ](/uhadoop/user/hadoop)提供用户侧问题汇总。
