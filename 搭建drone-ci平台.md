## 1. 需要拥有docker基础环境
安装方法参考文档[[docker引擎]]

## 2. 需要下载一些Drone的依赖
```
$ docker pull xxxx:5000/gobuild:1.8
$ docker pull xxxxxx:5000/drone:0.5
$ docker pull xxxx:5000/git
$ docker pull xxxxx:5000/email
$ docker pull xxxx:5000/alpine:3.5c
$ docker pull xxxxx:5000/alpine:3.5n
```

## 3. 创建一个存储目录
```
$ mkdir -p /data_0/drone
```

## 3. 运行Drone Server
```
$ docker run -i -t -d \
--privileged --restart=always --name=drone-server \
-p 80:8000 \
-v /data_0/drone:/var/lib/drone/ \
-e "DRONE_OPEN=true" \
-e "DRONE_ORGS=deepglint" \
-e "DRONE_GITHUB=true" \
-e "DRONE_GITHUB_CLIENT=fdfe234fedf555" \
-e "DRONE_GITHUB_SECRET=fdgdgfdgd234324rwer434" \
-e "DRONE_SECRET=sddss-sdds-sdsds-fgfdg-dfgfdgdgfdgdf" \
-e "DRONE_ADMIN=jiyun" \
ds.dfdf.com:5000/drone:0.5
```

## 4. 运行Drone Agent
```
$ docker run -i -t -d \
--privileged --restart=always --name=drone-agent \
-v /var/run/docker.sock:/var/run/docker.sock \
-e "DRONE_SERVER=ws://fff.fffff.com/ws/broker" \
-e "DRONE_SECRET=2321dd-dfdf22-dfe333-df43-dfdf3e22dsd2" \
dsdsweqeweweweewe:5000/drone:0.5 \
agent
```