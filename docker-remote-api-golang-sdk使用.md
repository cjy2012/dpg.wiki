## 1、开发机前置条件
- 开发机拥有golang执行环境
- 开发机docker容器包含需要开启的容器镜像
- 容器镜像发布到docker hub

## 2、启动容器的处理步骤
### 2.1 主要使用的API包
```
"github.com/docker/docker/api/types"
"github.com/docker/docker/api/types/container"
"github.com/docker/docker/client"
"golang.org/x/net/context"
```

### 2.2 启动容器的处理步骤
1、初始化api客户端
```
cli, err := client.NewEnvClient()
```
2、从本地或者远程库获得镜像
```
_, err = cli.ImagePull(ctx, "docker.io/library/alpine", types.ImagePullOptions{})
```
3、基于镜像创建容器

```
resp, err := cli.ContainerCreate(ctx, &container.Config{
		Image: imageName,
		Cmd:   cmdString,
	}, nil, nil, "")
```
&container.Config可以进行配置，主要配置项如下：
```
type Config struct {
	Hostname        string              // Hostname
	Domainname      string              // Domainname
	User            string              // User that will run the command(s) inside the container, also support user:group
	AttachStdin     bool                // Attach the standard input, makes possible user interaction
	AttachStdout    bool                // Attach the standard output
	AttachStderr    bool                // Attach the standard error
	ExposedPorts    nat.PortSet         `json:",omitempty"` // List of exposed ports
	Tty             bool                // Attach standard streams to a tty, including stdin if it is not closed.
	OpenStdin       bool                // Open stdin
	StdinOnce       bool                // If true, close stdin after the 1 attached client disconnects.
	Env             []string            // List of environment variable to set in the container
	Cmd             strslice.StrSlice   // Command to run when starting the container
	Healthcheck     *HealthConfig       `json:",omitempty"` // Healthcheck describes how to check the container is healthy
	ArgsEscaped     bool                `json:",omitempty"` // True if command is already escaped (Windows specific)
	Image           string              // Name of the image as it was passed by the operator (e.g. could be symbolic)
	Volumes         map[string]struct{} // List of volumes (mounts) used for the container
	WorkingDir      string              // Current directory (PWD) in the command will be launched
	Entrypoint      strslice.StrSlice   // Entrypoint to run when starting the container
	NetworkDisabled bool                `json:",omitempty"` // Is network disabled
	MacAddress      string              `json:",omitempty"` // Mac Address of the container
	OnBuild         []string            // ONBUILD metadata that were defined on the image Dockerfile
	Labels          map[string]string   // List of labels set to this container
	StopSignal      string              `json:",omitempty"` // Signal to stop a container
	StopTimeout     *int                `json:",omitempty"` // Timeout (in seconds) to stop a container
	Shell           strslice.StrSlice   `json:",omitempty"` // Shell for shell-form of RUN, CMD, ENTRYPOINT
}
```
4、给docker damon发送启动容器请求
```
if err := cli.ContainerStart(ctx, resp.ID, types.ContainerStartOptions{}); err != nil {
		panic(err)
}
```
resp.ID是由上一步创建得到的容器ID
通过上述几个步骤基本实现了本地docker container的golang启动
## 3、本地启动Docker简单镜像容器Golang-demo源码
```
package main

import (
	"fmt"
	"io"
	"os"
	"time"

	"github.com/docker/docker/api/types"
	"github.com/docker/docker/api/types/container"
	"github.com/docker/docker/client"
	"golang.org/x/net/context"
)

//startContainer is a way which can call docker host to run a container
//para:
//     imageRef:it is a ref for images repository
//     imagesName:it is the name of image,if not set tag,default tag is latest
//     cmdString:the command which can run in docker
func startContainer(imageRef string, imageName string) {
	ctx := context.Background()
	cli, err := client.NewEnvClient()
	if err != nil {
		panic(err)
	}

	_, err = cli.ImagePull(ctx, imageRef, types.ImagePullOptions{})
	if err != nil {
		panic(err)
	}

	resp, err := cli.ContainerCreate(ctx, &container.Config{
		Image: imageName,
	}, nil, nil, "")
	if err != nil {
		panic(err)
	}

	if err := cli.ContainerStart(ctx, resp.ID, types.ContainerStartOptions{}); err != nil {
		panic(err)
	}

	//	if _, err = cli.ContainerWait(ctx, resp.ID); err != nil {
	//		panic(err)
	//	}

	out, err := cli.ContainerLogs(ctx, resp.ID, types.ContainerLogsOptions{ShowStdout: true})
	if err != nil {
		panic(err)
	}

	io.Copy(os.Stdout, out)

	<-ch
}

var ch = make(chan int)

func main() {
	//local images repository//"ark.mytorchwood.com:5000/"
	imageRepository := "docker.io/cjydocker/test_image:1.0"
	//images name
	imageName := "cjydocker/test_image:1.0"
	//where to pull image from a remote repository
	//imageRef := imageRepository + imageName
	fmt.Println(imageRepository)
	cmdString := []string{"echo", "hello"}
	for i := 0; i < 200; i++ {
		go startContainer(imageRepository, imageName)
		time.Sleep(3 * time.Second)
		fmt.Println(i)
		ch <- 1
	}
}
```

### 3.1、 利用demo程序进行了多组本机测试
 - 第一组本机测试：串行调用10次，启动容器；结果：成功了8次，最后报错：
 ```
 panic: Error response from daemon: Get https://registry-1.docker.io/v2/library/alpine/manifests/latest: Get https://auth.docker.io/token?scope=repository%3Alibrary%2Falpine%3Apull&service=registry.docker.io: net/http: TLS handshake timeout
goroutine 1 [running]:
         main.startContainer(0xc42021f200, 0x18, 0x6e4e00, 0x6, 0xc42021f220, 0x2, 0x2)
	/home/deepglint/Go/src/go_client/local/runContainer/runContainer.go:28 +0x167
main.main()
	/home/deepglint/Go/src/go_client/local/runContainer/runContainer.go:65 +0x191
 ```

- 第二组本机测试：串行调用20次，启动容器；结果：20次全部成功。

- 第三组本机测试：串行调用50次，启动容器；结果：22次成功，报错：
```
panic: Error response from daemon: Get https://registry-1.docker.io/v2/: net/http: TLS handshake timeout

goroutine 1 [running]:
main.startContainer(0xc42021f200, 0x18, 0x6e4e00, 0x6, 0xc42021f220, 0x2, 0x2)
	/home/deepglint/Go/src/go_client/local/runContainer/runContainer.go:28 +0x167
main.main()
	/home/deepglint/Go/src/go_client/local/runContainer/runContainer.go:65 +0x191
```
- 第四组本机测试：串行调用50次，启动容器；结果：50次成功。
  针对前三组出现的问题，由于可能调用频繁，网络出错导致失败，所以每次调用后设置sleep1秒。最终没有出现类似问题了。
### 3.2、filespout镜像在123测试机多组实验demo源码
```
package main

import (
	"flag"
	"fmt"
	"io"
	"os"

	"github.com/docker/docker/api/types"
	"github.com/docker/docker/api/types/container"
	"github.com/docker/docker/client"
	"golang.org/x/net/context"
)

type FileVol struct {
	filePath string
}

//startContainer is a way which can call docker host to run a container
//para:
//     imageRef:it is a ref for images repository
//     imagesName:it is the name of image,if not set tag,default tag is latest
//     cmdString:the command which can run in docker// addr string, fileName string
func startContainer(imageRef string, imageName string, addr string, fileName string) {
	ctx := context.Background()
	cli, err := client.NewEnvClient()
	if err != nil {
		panic(err)
	}

	_, err = cli.ImagePull(ctx, imageRef, types.ImagePullOptions{})
	if err != nil {
		panic(err)
	}

	resp, err := cli.ContainerCreate(ctx, &container.Config{
		Image: imageName,
		//WorkingDir: "/testfilespoutaa",
		Volumes: map[string]struct{}{
			"/home/deepglint/data_0": {},
		},
		Cmd: []string{"./filespoutaa", "-addr", addr, "-file", fileName},
		//		Shell:        []string{"pwd"},
		AttachStdin:  true,
		AttachStdout: true,
		AttachStderr: true,
		Tty:          true,
	}, &container.HostConfig{
		Binds: []string{"/home/deepglint/data_0/111.264:/testfilespoutaa/data/111.264", "/home/deepglint/data_0/test.h264:/testfilespoutaa/data/test.h264"},
	}, nil, "")
	if err != nil {
		panic(err)
	}

	if err := cli.ContainerStart(ctx, resp.ID, types.ContainerStartOptions{}); err != nil {
		panic(err)
	}

	out, err := cli.ContainerLogs(ctx, resp.ID, types.ContainerLogsOptions{ShowStdout: true})
	if err != nil {
		panic(err)
	}

	io.Copy(os.Stdout, out)

}

func main() {
	addr := flag.String("addr", "", "mserverip:mserverudpport")
	filepath := flag.String("file", "", "h264 file path")
	flag.Parse()
	fmt.Printf("input args:addr = %s, 264filepath = %s \n", *addr, *filepath) //*addr, *filepath
	imageRepository := "docker.io/cjydocker/filespoutaa:1.0"
	imageName := "cjydocker/filespoutaa:1.0"
	fmt.Println(imageRepository)
	startContainer(imageRepository, imageName, *addr, *filepath)
}
```
- 第一组测试：开启100个容器；结果：100次全部成功，部署在123机器上，流从t2001~t2100,VLC测试成功。
## 5 、Docker remote api 使用注意事项
- 如果需要挂载目录或者文件，需要在Config以及HostConfig，标明挂载的路径以及mount的文件
- 本机需要将源264文件挂载到容器
## 6、Docker remote api-REST API
- 列举所有镜像：
```
  GET http://[serverIp]:[port]/images/json 
```
- 列举所有容器：
```
  GET http://[serverIp]:[port]/containers/json
```
- 创建新的容器：
``` 
  POST /containers/create
``` 
- 使用容器id获取该容器底层信息： 
```
  GET /containers/(container_id)/json 
```
- 获取容器内进程的清单：
``` 
  GET /containers/(container_id)/top
``` 
- 获取容器的标准输出和错误日志： 
```
  GET /containers/(container_id)/logs 
```
- 开启容器：
``` 
  POST /containers/(container_id)/start
```
- 停止容器：
``` 
  POST /containers/(container_id)/stop 
```
- 重启容器： 
```
  POST /containers/(container_id)/restart
```
- 终止容器： 
```
  POST /containers/(container_id)/kill  
```




