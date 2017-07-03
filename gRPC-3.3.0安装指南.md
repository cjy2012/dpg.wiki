### 1、gRPC安装

```
$ go get google.golang.org/grpc 
```

### 2、安装Protocol Buffers v3

```
https://github.com/google/protobuf/releases
```

- 解压下载的zip文件
- 更新环境变量PATH，添加protoc的bin到PATH

### 3、安装GO的protoc插件

```
$ go get -u github.com/golang/protobuf/{proto,protoc-gen-go} 
```
### 4、检查安装

```
$ protoc --version
libprotoc 3.3.0
```