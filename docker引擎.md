docker是一个开源的引擎，可以轻松的为任何应用创建一个轻量级的、可移植的、自给自足的容器。开发者在开发环境下编译测试通过的容器可以批量地在生产环境中部署，包括VMs（虚拟机）、bare metal、OpenStack 集群和其他的基础应用平台。docker有丰富地安装方式，在这里，我们提供基于Ubuntu14.0和Ubuntu16.0的快速安装。其他安装方式请参考官方安装文档[Install Docker Engine](https://docs.docker.com/engine/installation/)

## 1. 下载
Ubuntu14.04 x86_64 docker-engine_1.13.0下载：
```
$ wget http://xxxxxxxxx/install/docker-engine-1.13.0/\
docker-engine_1.13.0-0~ubuntu-trusty_amd64.deb --user=dg --password=xxxxxxxxxxx
```

Ubuntu16.04 x86_64 docker-engine_1.13.0下载：
```
$ wget http://xxxxxxxxxxxxx/install/docker-engine-1.13.0/\
docker-engine_1.13.0-0~ubuntu-xenial_amd64.deb --user=dg --password=xxxxxxxxxxxx
```
更多下载，请前往docker[官方下载](https://apt.dockerproject.org/repo/pool/main/d/docker-engine/)

## 2. 安装
```
$ sudo dpkg -i docker-engine_1.13.0-0~ubuntu-*_amd64.deb
```

在ubuntu 16.04系统下，如果显示问题如下：
```
$ sudo dpkg -i docker-engine_1.13.0-0~ubuntu-*_amd64.deb
(Reading database ... 100192 files and directories currently installed.)
Preparing to unpack docker-engine_1.13.0-0~ubuntu-xenial_amd64.deb ...
Unpacking docker-engine (1.13.0-0~ubuntu-xenial) over (1.13.0-0~ubuntu-xenial) ...
dpkg: dependency problems prevent configuration of docker-engine:
 docker-engine depends on libltdl7 (>= 2.4.6); however:
  Package libltdl7 is not installed.

dpkg: error processing package docker-engine (--install):
 dependency problems - leaving unconfigured
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for systemd (229-4ubuntu13) ...
Processing triggers for ureadahead (0.100.0-19) ...
Errors were encountered while processing:
 docker-engine
```
你可以尝试先安装一下依赖库：
```
sudo apt-get install libltdl7
```

如遇其他依赖问题，可以尝试使用apt-get update; apt-get -f install完成安装

## 3. 添加用户组
为了避免每次使用docker命令行指令时总是需要使用sudo以获得执行权限，可为docker添加一个用户组
```
$ sudo groupadd docker
$ sudo usermod -aG docker $USER
```

## 5. 运行第一个docker容器
```
$ docker run --rm ark.mytorchwood.com:5000/hello-world
```

如果一切正常，则会出现如下内容：
```
Unable to find image 'ark.mytorchwood.com:5000/hello-world:latest' locally
latest: Pulling from hello-world
983bfa07a342: Pull complete
Digest: sha256:2075ac87b043415d35bb6351b4a59df19b8ad154e578f7048335feeb02d0f759
Status: Downloaded newer image for ark.mytorchwood.com:5000/hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://cloud.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/engine/userguide/
```
此时，说明你的docker引擎安装正确

## 6. 将docker目录移到数据盘
有时，你的docker存放很多镜像，这样会大量占用你操作系统空间，可以建立一个软连接，将docker存储目录移到数据盘
```
$ ln -s /data_0/docker/ /var/lib/
```