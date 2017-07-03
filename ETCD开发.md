## 1.Etcd具体使用
### 1.1 Etcd API官方文档
```
http://coreos.com/etcd/docs/latest/v2/api.html
http://coreos.com/etcd/docs/latest/v2/admin_guide.html
```
### 1.2 Etcd api示例
启动一个单机实例，直接执行etcd即可，etcd使用4001来接收HTTP请求，7001作为集群节点通讯。
```
$etcd
....
2017-05-31 14:20:53.931063 I | etcdserver: advertise client URLs = http://localhost:2379,http://localhost:4001
2017-05-31 14:20:53.931079 I | etcdserver: initial advertise peer URLs=http://localhost:2380,http://localhost:7001
```
- 查看版本：
```
curl -L http://127.0.0.1:4001/version
return：
{
etcdserver: "2.3.0",
etcdcluster: "2.3.0"
}
```
- set操作
```
curl http://127.0.0.1:4001/v2/keys/message -XPUT -d value="Hello world"
return：
{
    "action": "set",
    "node": {
        "createdIndex": 2,
        "key": "/message",
        "modifiedIndex": 2,
        "value": "Hello world"
    }
}
```
- get操作
```
curl http://127.0.0.1:4001/v2/keys/message
return：
{
    "action": "get",
    "node": {
        "createdIndex": 2,
        "key": "/message",
        "modifiedIndex": 2,
        "value": "Hello world"
    }
}
```
更多API使用示例请看[API文档](http://coreos.com/etcd/docs/latest/v2/api.html)
## 2.Etcd建立集群测试示例
### 2.1 Etcd的配置选项中，比较重要的有下面几项
 ● –data-dir 指定节点的数据存储目录，若不指定，则默认是当前目录。这些数据包括节点ID，集群ID，集群初始化配置，Snapshot文件，若未指 定–wal-dir，还会存储WAL文件 

 ● –wal-dir 指定节点的was文件存储目录，若指定了该参数，wal文件会和其他数据文件分开存储 

 ● –name 节点名称 

 ● –initial-advertise-peer-urls 告知集群其他节点的URL，tcp2380端口用于集群通信 

 ● –listen-peer-urls 监听URL，用于与其他节点通讯 

 ● –advertise-client-urls 告知客户端的URL, 也就是服务的URL，tcp2379端口用于监听客户端请求 

 ● –initial-cluster-token 集群的ID 

 ● –initial-cluster 集群中所有节点 

 ● –initial-cluster-state 集群状态，new为新创建集群，existing为已存在的集群

### 2.2 Etcd建立集群
- 目前支持三种发现方式：Static，etcd Discovery，DNS Discovery
 
   1. Static适用于有固定IP的主机节点 

   2. etcd Discovery适用于DHCP环境 

   3. DNS Discovery依赖DNS SRV记录

- Static方式建立集群，官方[文档](http://coreos.com/etcd/docs/latest/v2/clustering.html)：

   static 方式是最简单的一种搭建 etcd 的方式。不像其他两种方式， static方式不需要任何额外的服务，只需要你知道你准备用来运行etcd的所有节点(的name和ip)。首先我们需要构造一个描述集群所有节点的参数，这个参数可以以命令行参数的方式传给etcd程序，也可以以环境变量的方式。

如果以环境变量的方式：
```
ETCD_INITIAL_CLUSTER="infra0=http://10.0.1.10:2380,infra1=http://10.0.1.11:2380,infra2=http://10.0.1.12:2380"
ETCD_INITIAL_CLUSTER_STATE=new
```
如果用命令行参数，应该将下列参数附在etcd的启动命令后面：
```
--initial-cluster infra0=http://10.0.1.10:2380,infra1=http://10.0.1.11:2380,infra2=http://10.0.1.12:2380 \
--initial-cluster-state new
```
其中 -initial-cluster-state new 表示这是在从无到有搭建 etcd 集群。-initial-cluster 参数描述了这个新集群中总共有哪些节点，其中每个节点用 name=ip的形式描述，节点之间用,分隔。

接着，分别在3个节点上启动 etcd，以命令行参数方式启动为例：
```
$ etcd --name infra0 --initial-advertise-peer-urls http://10.0.1.10:2380 \
  --listen-peer-urls http://10.0.1.10:2380 \
  --listen-client-urls http://10.0.1.10:2379,http://127.0.0.1:2379 \
  --advertise-client-urls http://10.0.1.10:2379 \
  --initial-cluster-token etcd-cluster-1 \
  --initial-cluster infra0=http://10.0.1.10:2380,infra1=http://10.0.1.11:2380,infra2=http://10.0.1.12:2380 \
  --initial-cluster-state new
```
```
$ etcd --name infra1 --initial-advertise-peer-urls http://10.0.1.11:2380 \
  --listen-peer-urls http://10.0.1.11:2380 \
  --listen-client-urls http://10.0.1.11:2379,http://127.0.0.1:2379 \
  --advertise-client-urls http://10.0.1.11:2379 \
  --initial-cluster-token etcd-cluster-1 \
  --initial-cluster infra0=http://10.0.1.10:2380,infra1=http://10.0.1.11:2380,infra2=http://10.0.1.12:2380 \
  --initial-cluster-state new
```
```
$ etcd --name infra2 --initial-advertise-peer-urls http://10.0.1.12:2380 \
  --listen-peer-urls http://10.0.1.12:2380 \
  --listen-client-urls http://10.0.1.12:2379,http://127.0.0.1:2379 \
  --advertise-client-urls http://10.0.1.12:2379 \
  --initial-cluster-token etcd-cluster-1 \
  --initial-cluster infra0=http://10.0.1.10:2380,infra1=http://10.0.1.11:2380,infra2=http://10.0.1.12:2380 \
  --initial-cluster-state new
```
**注意**：值得注意的是，无论是-initial-cluster参数，还是对应的环境变量，只有在第一次启动etcd的时候才起作用。之后如果重启 etcd，这个参数或环境变量会被自动忽略。所以当成功初始化了一个etcd集群以后，你就不在需要这个参数或环境变量了。

启动etcd进程后查看集群：
```
$ etcdctl member list
```
## 3.GO Etcd client API示例
主要利用GO Etcd Client Api,具体可看[API文档](https://godoc.org/github.com/coreos/etcd/client)，以下是GO配置Etcd监听客户端，并设置key值示例：
```
package main

import (
	"fmt"

	"github.com/coreos/etcd/client"
	"golang.org/x/net/context"
)

func main() {
	cfg := client.Config{
		Endpoints: []string{"http://127.0.0.1:2379"},
	}

	c, err := client.New(cfg)
	if err != nil {
		panic(err)
	}

	version, err := c.GetVersion(context.Background())
	fmt.Println(version)
	if err != nil {
		panic(err)
	}

	kAPI := client.NewKeysAPI(c)

	// create a new key /hello with the value "hello etcd"
	_, err = kAPI.Create(context.Background(), "/hello", "hello etcd")
	if err != nil {
		panic(err)
	}

	_, err = kAPI.Get(context.Background(), "/foo", nil)
	if err != nil {
		panic(err)
	}
}
```
