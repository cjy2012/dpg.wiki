## 1. Docker Swarm
   Swarm 在 Docker1.12版本之前属于一个独立的项目，在Docker1.12 版本发布之后，该项目合并到了Docker中，成为Docker的一个子项目。目前，Swarm是Docker社区提供的唯一一个原生支持Docker集群管理的工具。
![docker structure](http://dockerone.com/uploads/article/20150908/11f6d762768d27db4553924173c83adb.JPG)
## 2.利用Docker Swarm建立集群
- 服务器:

  10.163.235.8 ubuntu-node1

  10.163.232.24 ubuntu-node2

  10.163.178.244 ubuntu-node3

- 开放端口2377 tcp端口, 7946 4789 tcp udp 端口

- swarm1.12+有关集群的docker命令如下：

   docker swarm：集群管理，子命令有init, join,join-token, leave, update

   docker node：节点管理，子命令有demote, inspect,ls, promote, rm, ps, update

   docker service：服务管理，子命令有create, inspect, ps, ls ,rm , scale, update

### 2.1 Swarm集群创建步骤

1、在swarm manager(ubuntu-node1:10.163.235.8)初始化swarm集群：
```
$docker swarm init --listen-addr 10.163.235.8:2377
swarm initialized: current node (zck38lofwpmmh7wb9ltaytj7g) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join \
    --token SWMTKN-1-20yd2b9jqnp3le6s3c9c3k92ql9rss0tjxtxhxnmn06esqjlaw-2aqzzrixhopjwjfyqzst5b01z \
    10.163.235.8:2377
```
查看结果：
```
$docker node ls
```
2、添加其他节点,在ubuntu-node2、ubuntu-node3节点上执行：
```
$docker swarm join \
    --token SWMTKN-1-20yd2b9jqnp3le6s3c9c3k92ql9rss0tjxtxhxnmn06esqjlaw-2aqzzrixhopjwjfyqzst5b01z \
    10.163.235.8:2377
```
3、在swarm manager查看结果
```
$docker node ls
```
4、创建一个overlay 跨主机网络
  查看原有网络，可以看到在swarm上默认已有一个名为ingress的overlay 网络,默认在swarm里使用，自己创建一个新的网络
```
$docker network ls
```
  创建一个新的overlay网络
```
$docker network create --driver overlay docker-net
```
5、在新的跨主机overlay 网络(docker-net)上创建应用
```
$docker service create --replicas 2 --name helloworld --network=docker-net  alpine ping docker.com
```
查看部署结果：
```
docker service ls
```

