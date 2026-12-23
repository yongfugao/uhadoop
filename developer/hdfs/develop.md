# HDFS 开发指南

HDFS 支持通过 Hadoop Java API 以及 WebHDFS、HttpFS 两种 HTTP 接口访问。文中 `uhadoop-******-master1` 和 `uhadoop-******-master2` 表示两个 Master 节点的主机名，`******` 为实际集群标识。以下代码和命令示例以 `hadoop` 用户或具有 HDFS 访问权限的用户执行。

## Java 客户端

### 依赖与初始化

Maven 项目引入的 `hadoop-client` 依赖版本应与集群 Hadoop 版本一致，可通过 `hadoop version` 查看集群版本。在 `pom.xml` 中将 `hadoop.version` 设置为对应版本。

```xml
<dependency>
  <groupId>org.apache.hadoop</groupId>
  <artifactId>hadoop-client</artifactId>
  <version>${hadoop.version}</version>
</dependency>
```

从集群节点或 Client 节点的 `/home/hadoop/conf/` 目录复制 `core-site.xml` 和 `hdfs-site.xml` 到应用程序的配置目录，在程序中加载这两个配置文件，再通过 `hdfs://Ucluster/` 访问 HDFS。

```java
Configuration conf = new Configuration();
conf.addResource(new Path("/path/to/hdfs-site.xml"));
conf.addResource(new Path("/path/to/core-site.xml"));
FileSystem fs = FileSystem.get(new URI("hdfs://Ucluster/"), conf);
```

两个配置文件包含 NameNode HA 的 nameservice 和 NameNode 地址，客户端会自动选择 Active NameNode。不要在程序或配置中写死 Master 节点 IP。使用完成后调用 `fs.close()` 关闭 FileSystem。

### 上传和下载文件

使用 `copyFromLocalFile` 上传本地文件，使用 `copyToLocalFile` 下载 HDFS 文件。也可以通过 `fs.create` 和 `fs.open` 获取流进行读写。

```java
fs.copyFromLocalFile(new Path("local_src.txt"), new Path("/tmp/hdfs_dst.txt"));
fs.copyToLocalFile(new Path("/tmp/hdfs_dst.txt"), new Path("local_dst.txt"));
```

### 写文件和追加文件

创建文件并写入内容。`fs.create(path, true)` 中的 `true` 表示文件已存在时覆盖。追加文件使用 `fs.append`，待追加的文件必须已经存在，并且没有其他客户端正在写入。

```java
try (FSDataOutputStream out = fs.create(new Path("/tmp/Write.txt"), true)) {
    out.write("hello hdfs api\n".getBytes(StandardCharsets.UTF_8));
    out.hsync();
}

try (FSDataOutputStream out = fs.append(new Path("/tmp/Write.txt"))) {
    out.write("append line\n".getBytes(StandardCharsets.UTF_8));
    out.hsync();
}
```

### 读取文件

调用 `fs.open` 获取文件的输入流，再按需使用 `BufferedReader` 或 `IOUtils.copyBytes` 读取内容。

```java
try (FSDataInputStream in = fs.open(new Path("/tmp/Write.txt"));
     BufferedReader reader = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8))) {
    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
}
```

### 删除文件

使用 `fs.delete(path, recursive)` 删除文件或目录，第二个参数表示是否递归删除。该接口直接删除数据，不经过回收站。

```java
boolean deleted = fs.delete(new Path("/tmp/hdfs_dst.txt"), false);
System.out.println(deleted);
```

### 移动或重命名文件

使用 `fs.rename` 移动或重命名文件或目录。源路径和目标路径需要位于同一个文件系统内。

```java
boolean renamed = fs.rename(new Path("/tmp/hdfs_dst.txt"), new Path("/tmp/hdfs_renamed.txt"));
System.out.println(renamed);
```

### 创建和递归删除目录

使用 `fs.mkdirs` 嵌套创建目录，删除目录时先确认目录存在，再使用 `fs.delete` 递归删除。

```java
fs.mkdirs(new Path("/tmp/test1/test2"));

Path dir = new Path("/tmp/test1");
if (fs.exists(dir)) {
    fs.delete(dir, true);
}
```

### 递归查看文件和块信息

使用 `fs.listFiles(path, true)` 递归列出目录下的文件，`LocatedFileStatus` 提供文件长度、副本数和块位置信息。

```java
RemoteIterator<LocatedFileStatus> files = fs.listFiles(new Path("/tmp"), true);
while (files.hasNext()) {
    LocatedFileStatus file = files.next();
    BlockLocation[] blocks = file.getBlockLocations();
    System.out.println(file.getPath() + "\t" + file.getLen() + "\t" + file.getReplication() + "\tblocks=" + blocks.length);
    for (BlockLocation block : blocks) {
        System.out.println(String.join(",", block.getHosts()));
    }
}
```

以上 Java 示例省略了类导入和异常处理。

## 选择 WebHDFS 或 HttpFS

WebHDFS 是 NameNode 和 DataNode 自带的 REST 接口。客户端先访问 NameNode 的 50070 端口，接口返回 HTTP 307 重定向到 DataNode 的 50075 端口，再由客户端与 DataNode 传输数据。使用 WebHDFS 的机器需要能解析集群主机名，并能访问 Master 和 DataNode 的端口。

HttpFS 是运行在 Master 节点上的代理服务，端口为 14000。使用 HttpFS 的机器只需要访问 Master 节点，不需要访问每个 DataNode。HttpFS 经过一层代理转发，性能上会有一定开销。

## WebHDFS

WebHDFS 请求路径由 `/webhdfs/v1` 加 HDFS 路径组成。例如 `/webhdfs/v1/tmp/uhadoop.txt` 对应 HDFS 的 `/tmp/uhadoop.txt`。

访问 WebHDFS 的机器需要能解析集群节点主机名。无法解析时，在本机 hosts 文件中加入集群节点的映射。集群访问方式见[集群访问](/uhadoop/developer/access)，浏览器访问方式见[服务WebUI接入指南](/uhadoop/developer/webui)。

集群有两个 NameNode，同一时刻只有一个处于 Active 状态。向 Standby NameNode 发送 WebHDFS 请求会返回 HTTP 403，错误类型为 `StandbyException`，错误消息为 `Operation category READ is not supported in state standby`。请求前可以用 `hdfs haadmin -getAllServiceState` 确认 Active 节点，操作见[HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)。客户端程序请使用 `hdfs://Ucluster` 访问 HDFS，不要在应用中写死 Master 地址。

以下示例使用 master1。

```bash
# 创建文件，返回 HTTP 201
echo "hello uhadoop" > uhadoop.txt
curl -i -L -X PUT -T uhadoop.txt "http://uhadoop-******-master1:50070/webhdfs/v1/tmp/uhadoop.txt?op=CREATE&overwrite=true&user.name=hadoop"
# 追加文件，返回 HTTP 200
echo "appended line" > append.txt
curl -i -L -X POST -T append.txt "http://uhadoop-******-master1:50070/webhdfs/v1/tmp/uhadoop.txt?op=APPEND&user.name=hadoop"
# 读取文件
curl -i -L "http://uhadoop-******-master1:50070/webhdfs/v1/tmp/uhadoop.txt?op=OPEN&user.name=hadoop"
# 删除文件，返回 HTTP 200
curl -i -X DELETE "http://uhadoop-******-master1:50070/webhdfs/v1/tmp/uhadoop.txt?op=DELETE&user.name=hadoop"
```

创建请求返回 HTTP 201。`-L` 会跟随 307 重定向，把文件写入 DataNode 的 50075 端口。文件不存在时可以省略 `overwrite=true`，保留该参数便于重复执行。追加请求返回 HTTP 200。读取响应返回文件内容。

### 处理 307 重定向

WebHDFS 的文件读写请求由 NameNode 返回 HTTP 307，响应头 `Location` 指向 DataNode 的 50075 端口。使用 `curl -L` 可以自动跟随重定向，用一条命令完成操作。如果不使用 `-L`，需要从第一次响应中取出 `Location`，再向该地址发送数据请求。

## HttpFS

HttpFS 运行在 Master 节点，master1 和 master2 的 14000 端口都提供 HttpFS 服务。HttpFS 请求必须在 URL 中携带 `user.name`，否则服务端返回 HTTP 401 `Authentication required`。以下示例使用 master1，也可以将主机名替换为 master2。

```bash
# 创建文件，返回 HTTP 201，响应内容包含 Location 字段
echo "httpfs uhadoop" > httpfs_uhadoop.txt
curl -i -X PUT -T httpfs_uhadoop.txt -H "Content-Type: application/octet-stream" "http://uhadoop-******-master1:14000/webhdfs/v1/tmp/httpfs_uhadoop.txt?op=CREATE&overwrite=true&user.name=hadoop&data=true"
# 追加文件，返回 HTTP 200
echo "append httpfs" > append_httpfs.txt
curl -i -X POST -T append_httpfs.txt -H "Content-Type: application/octet-stream" "http://uhadoop-******-master1:14000/webhdfs/v1/tmp/httpfs_uhadoop.txt?op=APPEND&user.name=hadoop&data=true"
# 读取文件，返回 HTTP 200 和文件内容
curl -i -L "http://uhadoop-******-master1:14000/webhdfs/v1/tmp/httpfs_uhadoop.txt?op=OPEN&user.name=hadoop"
# 删除文件，返回 HTTP 200
curl -i -X DELETE "http://uhadoop-******-master1:14000/webhdfs/v1/tmp/httpfs_uhadoop.txt?op=DELETE&user.name=hadoop"
```

## 相关页面

- [HDFS概述](/uhadoop/developer/hdfs/overview)介绍架构和基本概念。
- [HDFS 基础使用](/uhadoop/developer/hdfs/basic)介绍常用文件命令。
- [HDFS 高阶使用](/uhadoop/developer/hdfs/advanced)介绍服务重启、数据均衡、DFSAdmin 命令和副本管理。
- [HDFS 最佳实践](/uhadoop/developer/hdfs/best-practices)介绍回收站和读写注意事项。
- [HDFS 常见问题](/uhadoop/developer/hdfs/faq)汇总常见问题。
- [集群访问](/uhadoop/developer/access)和[服务WebUI接入指南](/uhadoop/developer/webui)介绍接入方式。
- [Hadoop FAQ](/uhadoop/user/hadoop)提供用户侧问题汇总。
