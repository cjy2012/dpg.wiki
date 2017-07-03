docker私有仓库用来管理，存放docker私有镜像。请注意，拥有一个统一的私有仓库，你在工作中所开发的docker镜像需要提交到这个统一的仓库中。在这里，我们提供关于docker registry v2的安装方式，请不要在工作中使用你自己安装的私有仓库。

# 1 环境配置
- 首先，你需要拥有状态良好的docker引擎，安装方法参考：[[docker引擎]]
- 修改/etc/ssl/openssl.cnf中v3_ca部分：
```
[ v3_ca ]
subjectAltName = IP:xx.xx.xx.xx
```
这个很重要，否则在后面会报registry endpoint...x509: cannot validate certificate for ... because it doesn't contain any IP SANs

－ 生成key／cert
```
openssl req -x509 -days 3650 -subj '/CN=ark.mytorchwood.com/' \
-nodes -newkey rsa:2048 -keyout /certs/registry.key -out /certs/registry.crt;
```

# 2 下载和运行
- 下载registry到本地
```
$ docker pull xxx:5000/registry:2.6.0
```
- 运行
```
docker run -i -t -d -p 5000:5000 --restart=always --name registry \
-v /certs:/certs \
-e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/registry.crt \
-e REGISTRY_HTTP_TLS_KEY=/certs/registry.key \
-v /data_0/docker:/var/lib/registry \
ark.mytorchwood.com:5000/registry:2.6.0
```
- 关联registry
```
$ cat /certs/registry.crt >> /etc/docker/certs.d/xxxxx:5000/ca.crt
```
