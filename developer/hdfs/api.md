# HDFS 数据访问接口

HDFS 提供 WebHDFS 和 HttpFS 两种 HTTP 接口，也可以通过 Hadoop 客户端库访问。文中 `uhadoop-******-master1` 和 `uhadoop-******-master2` 表示两个 Master 节点的主机名，`******` 为实际集群标识。以下接口示例通过 URL 中的 `user.name=hadoop` 指定访问用户。

## 选择 WebHDFS 或 HttpFS

WebHDFS 是 NameNode 和 DataNode 自带的 REST 接口。客户端先访问 NameNode 的 50070 端口，接口返回 HTTP 307 重定向到 DataNode 的 50075 端口，再由客户端与 DataNode 传输数据。使用 WebHDFS 的机器需要能解析集群主机名，并能访问 Master 和 DataNode 的端口。

HttpFS 是运行在 Master 节点上的代理服务，端口为 14000。使用 HttpFS 的机器只需要访问 Master 节点，不需要访问每个 DataNode。HttpFS 经过一层代理转发，性能上会有一定开销。

## WebHDFS

WebHDFS 请求路径由 `/webhdfs/v1` 加 HDFS 路径组成。例如 `/webhdfs/v1/tmp/uhadoop.txt` 对应 HDFS 的 `/tmp/uhadoop.txt`。

访问 WebHDFS 的机器需要能解析集群节点主机名。无法解析时，在本机 hosts 文件中加入集群节点的映射。集群访问方式见[集群访问](/uhadoop/developer/access)，浏览器访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

集群有两个 NameNode，同一时刻只有一个处于 Active 状态。向 Standby NameNode 发送 WebHDFS 请求会返回 HTTP 403，错误类型为 `StandbyException`，错误消息为 `Operation category READ is not supported in state standby`。请求前可以用 `hdfs haadmin -getAllServiceState` 确认 Active 节点，操作见[HDFS 运维管理](/uhadoop/developer/hdfs/operations)。客户端程序请使用 `hdfs://Ucluster` 访问 HDFS，不要在应用中写死 Master 地址。

以下示例使用 master1。

### 创建文件

准备本地文件后发送创建请求。

```bash
echo "hello uhadoop" > uhadoop.txt
curl -i -L -X PUT -T uhadoop.txt "http://uhadoop-******-master1:50070/webhdfs/v1/tmp/uhadoop.txt?op=CREATE&overwrite=true&user.name=hadoop"
```

请求返回 HTTP 201。`-L` 会跟随 307 重定向，把文件写入 DataNode 的 50075 端口。文件不存在时可以省略 `overwrite=true`，保留该参数便于重复执行。

### 追加文件

准备待追加的本地文件后发送追加请求。

```bash
echo "appended line" > append.txt
curl -i -L -X POST -T append.txt "http://uhadoop-******-master1:50070/webhdfs/v1/tmp/uhadoop.txt?op=APPEND&user.name=hadoop"
```

请求返回 HTTP 200，本地文件内容追加到 HDFS 文件末尾。

### 读取文件

执行读取请求可以获取文件内容。

```bash
curl -i -L "http://uhadoop-******-master1:50070/webhdfs/v1/tmp/uhadoop.txt?op=OPEN&user.name=hadoop"
```

响应返回文件内容。

### 删除文件

执行删除请求删除 HDFS 文件。

```bash
curl -i -X DELETE "http://uhadoop-******-master1:50070/webhdfs/v1/tmp/uhadoop.txt?op=DELETE&user.name=hadoop"
```

请求返回 HTTP 200。

### 处理 307 重定向

WebHDFS 的文件读写请求由 NameNode 返回 HTTP 307，响应头 `Location` 指向 DataNode 的 50075 端口。使用 `curl -L` 可以自动跟随重定向，用一条命令完成操作。如果不使用 `-L`，需要从第一次响应中取出 `Location`，再向该地址发送数据请求。

## HttpFS

HttpFS 运行在 Master 节点，master1 和 master2 的 14000 端口都提供 HttpFS 服务。使用 HttpFS 的机器只需要访问 Master 节点，不要求访问每个 DataNode。HttpFS 是代理 Web 应用，性能上会有一定开销。

HttpFS 请求必须在 URL 中携带 `user.name`，否则服务端返回 HTTP 401 `Authentication required`。以下示例使用 master1。当前集群的 master2 同样在 14000 端口提供 HttpFS 服务。

### 创建文件

准备本地文件后发送创建请求。

```bash
echo "httpfs uhadoop" > httpfs_uhadoop.txt
curl -i -X PUT -T httpfs_uhadoop.txt -H "Content-Type: application/octet-stream" "http://uhadoop-******-master1:14000/webhdfs/v1/tmp/httpfs_uhadoop.txt?op=CREATE&overwrite=true&user.name=hadoop&data=true"
```

请求返回 HTTP 201，响应内容包含 `Location` 字段。

### 追加文件

准备待追加的本地文件后发送追加请求。

```bash
echo "append httpfs" > append_httpfs.txt
curl -i -X POST -T append_httpfs.txt -H "Content-Type: application/octet-stream" "http://uhadoop-******-master1:14000/webhdfs/v1/tmp/httpfs_uhadoop.txt?op=APPEND&user.name=hadoop&data=true"
```

请求返回 HTTP 200。

### 读取文件

执行读取请求可以获取文件内容。

```bash
curl -i -L "http://uhadoop-******-master1:14000/webhdfs/v1/tmp/httpfs_uhadoop.txt?op=OPEN&user.name=hadoop"
```

请求返回 HTTP 200 和文件内容。

### 删除文件

执行删除请求删除 HDFS 文件。

```bash
curl -i -X DELETE "http://uhadoop-******-master1:14000/webhdfs/v1/tmp/httpfs_uhadoop.txt?op=DELETE&user.name=hadoop"
```

请求返回 HTTP 200。

## 客户端程序访问

应用程序也可以使用 Hadoop 客户端库直接访问 HDFS。从集群节点或 Client 节点的 `/home/hadoop/conf/` 目录复制 `core-site.xml` 和 `hdfs-site.xml` 到应用程序所在机器，在程序中加载这两个配置文件，再通过 `hdfs://Ucluster/` 访问 HDFS。

两个配置文件包含 NameNode HA 的 nameservice 和两个 NameNode 地址，客户端会自动选择 Active NameNode。不要在程序或配置中写死 Master 节点 IP。

Java 示例代码如下，示例省略了异常处理和类导入。

```java
Configuration conf = new Configuration();
conf.addResource(new Path("/path/to/core-site.xml"));
conf.addResource(new Path("/path/to/hdfs-site.xml"));
FileSystem fs = FileSystem.get(new URI("hdfs://Ucluster/"), conf);
fs.listStatus(new Path("/"));
```

更多客户端访问说明见 [Hadoop FAQ](/uhadoop/user/hadoop)。

## 相关页面

以下页面提供相关操作说明。

- 文件操作命令见[HDFS 命令参考](/uhadoop/developer/hdfs/commands)。
- 服务状态、健康检查和数据均衡见[HDFS 运维管理](/uhadoop/developer/hdfs/operations)。
- 集群访问方式见[集群访问](/uhadoop/developer/access)，浏览器访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。
- 常见问题见 [Hadoop FAQ](/uhadoop/user/hadoop)。
