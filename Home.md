## 1、ETCD
ETCD是用于共享配置和服务发现的分布式，一致性的KV存储系统。ETCD使用Raft协议来维护集群内各个节点状态的一致性。简单说，ETCD集群是一个分布式系统，由多个节点相互通信构成整体对外服务，每个节点都存储了完整的数据，并且通过Raft协议保证每个节点维护的数据是一致的。
### 2 ETCD本地安装配置
ETCD Linux x86_64 下载
```
 wget https://github.com/coreos/etcd/releases/download/v2.3.0/etcd-v2.3.0-linux-amd64.tar.gz
```
ETCD Darwin x86_64 下载
```
 wget https://github.com/coreos/etcd/releases/download/v2.3.0/etcd-v2.3.0-darwin-amd64.tar.gz
```
### 2.1 ETCD本地安装
解压后，包含两个可执行文件etcd、etcdctl以及两个README文件。etcd是etcd服务程序，而etcdctl是一个客户端工具：
```
解压：tar xvzf etcd-v2.3.0-*-amd64.tar.gz
cd etcd-v2.3.0-*-amd64/
ln -s `pwd`/etcd /usr/bin/etcd
ln -s `pwd`/etcdctl /usr/bin/etcdctl
```
### 2.2 验证版本号
```
etcd -version
```
## 3 Docker方式安装运行Etcd
### 3.1 运行Etcd单节点在Docker下，首先添加主机的IP参数：
```
export HostIP="192.168.12.50"
```
### 3.2 运行Docker容器，其中Etcd版本可以选择，例如: quay.io/coreos/etcd:v2.3.0
```
docker run -d -v /usr/share/ca-certificates/:/etc/ssl/certs -p 4001:4001 -p 2380:2380 -p 2379:2379 \
 --name etcd quay.io/coreos/etcd \
 -name etcd0 \
 -advertise-client-urls http://${HostIP}:2379,http://${HostIP}:4001 \
 -listen-client-urls http://0.0.0.0:2379,http://0.0.0.0:4001 \
 -initial-advertise-peer-urls http://${HostIP}:2380 \
 -listen-peer-urls http://0.0.0.0:2380 \
 -initial-cluster-token etcd-cluster-1 \
 -initial-cluster etcd0=http://${HostIP}:2380 \
 -initial-cluster-state new
```
### 3.3 验证是否部署成功
GET: http://host_ip:4001/version
