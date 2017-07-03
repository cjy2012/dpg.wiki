Go 是一个开源的编程语言，它能让构造简单、可靠且高效的软件变得容易。本文档中，我们提供了go-1.8版本的下载和安装方法，其他类型或版本的安装，请参考[官方安装文档](https://golang.org/doc/install)

## 1. Go引擎安装
### 1.1. 下载
go-1.8 Darwin x86_64 下载
```
$ wget http://xxxxxxxxx/install/go-1.8/\
go1.8.darwin-amd64.tar.gz --user=dg --password=On1shiuva4
```
go-1.8 Linux x86_64 下载
```
$ wget http://xxxxxxxxx/install/go-1.8/\
go1.8.linux-amd64.tar.gz --user=dg --password=On1shiuva4
```

### 1.2. 安装
解压文件到/user/local目录下
```
$ sudo tar -C /usr/local -xzvf go1.8.*-amd64.tar.gz
```
之后，需要配置你的环境变量，加入如下内容：
```
export GOROOT=/usr/local/go
export PATH=$PATH:$GOROOT/bin
export GOPATH=［在此处加入你自己的Go工作目录］
```

### 1.3. 测试你的Go开发环境
测试你的Go版本：
```
$ go version
```
你看到如下内容，说明你的安装和环境变量配置是正确的：
```
go version go1.8 darwin/amd64
```
测试你的第一个Go语言程序：
编译文件main.go，文件内容如下：
```
package main

import "fmt"

func main() {
    fmt.Printf("hello, world\n")
}
```
之后运行go run命令查看运行结果：
```
$ go run main.go
$ hello, world
```
如果需要了解你的Go环境变量中，配置和编译相关的全部内容，可以运行go env来进行查看，例如：
```
$ go env
GOARCH="amd64"
GOBIN="/usr/local/go/bin"
GOEXE=""
GOHOSTARCH="amd64"
GOHOSTOS="darwin"
GOOS="darwin"
GOPATH="/Users/Leo/Documents/Go"
GORACE=""
GOROOT="/usr/local/go"
GOTOOLDIR="/usr/local/go/pkg/tool/darwin_amd64"
GCCGO="gccgo"
CC="clang"
GOGCCFLAGS="-fPIC -m64 -pthread -fno-caret-diagnostics -Qunused-arguments -fmessage-length=0 -gno-record-gcc-switches -fno-common"
CXX="clang++"
CGO_ENABLED="1"
PKG_CONFIG="pkg-config"
CGO_CFLAGS="-g -O2"
CGO_CPPFLAGS=""
CGO_CXXFLAGS="-g -O2"
CGO_FFLAGS="-g -O2"
CGO_LDFLAGS="-g -O2"
```

## 2. Go IDE安装
使用Sublime Text 3作为你Go语言的IDE，因为在Sublime Text 3有丰富的插件来提高你的生产效率安装方法参考[官方文档](http://www.sublimetext.com/3)，之后你需要安装一些插件来进行自动格式化，自动提示等功能

### 2.1. 下载
sublime-3126 Darwin x86_64 下载
```
$ wget http://ark.mytorchwood.com:6688/install/sublime-3126/\
sublime-text_build-3126_amd64.dmg --user=dg --password=On1shiuva4
```
sublime-3126 Ubuntu x86_64 下载
```
$ wget http://ark.mytorchwood.com:6688/install/sublime-3126/\
sublime-text_build-3126_amd64.deb --user=dg --password=On1shiuva4
```

### 2.2. 安装
Mac版本按照提示默认安装，Ubuntu版本安装如下：
```
$ sudo dpkg -i sublime-text_build-3126_amd64.deb
```

### 2.3. 安装Sublime插件
需要安装一个sublime的pakcage control功能，用于接下来安装sublime插件。

1、在打开软件后，按下快捷键 Ctrl+\`，（\`这个符号为英文半角模式下，按下 Tab 键上方、数字键1左边的那个按键），此时会打开一个命令窗口，复制并输入以下内容，最后回车：

```
import urllib.request,os,hashlib; h = 'eb2297e1a458f27d836c04bb0cbaf282' + 'd0e7a3098092775ccb37ca9d6b2e4b7d'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)
```

如有报错，请下载如下内容：

```
wget http://ark.mytorchwood.com:6688/install/sublime-3126/Package%20Control.sublime-package --user=dg --password=On1shiuva4
```

在Sublime Text 3中打开Preferences > Browse Packages…目录，向上一层，打开Installed Packages文件夹，拷贝Package Control.sublime-package到Installed Packages/目录下，并重启Sublime Text 3

2、重启Sublime Text 3之后，你就可以发现在 Preferences 这个菜单下出现了菜单项 Package Control

3、在sublime中，按住快捷键 shift + ctrl + p，在弹出框中输入install package，回车，稍微等待一下，有变化后说明安装完毕

4、此时输入gosublime，回车（可能需要稍微等待下，可以看sublime最下面的状态）

5、gosublime安装完成后，Preferences -> package settings -> GoSublime -> Settings - Uesrs需要配置下GOPATH，GOROOT

6、配置你的GOPATH和GOROOT
```
{
    "env": {
        "GOPATH": "你的GOPATH地址",
        "GOROOT": "你的GOROOT地址"
    }
}
```

7、重启sublime，编写一个测试代码，检查是否出现自动提示功能

### 2.4. 安装goimports
goimports 可以将import包自动添加或删除，自动将系统包和外部依赖包空行分隔，下面给出以Sublime Text 3为IDE的安装方法

下载goimports: 
```
go get code.google.com/p/go.tools/cmd/goimports
```
配置sublime text 3，打开Preferences->Package Settings->GoSublime->Setting-User，添加以下内容：
```
{
    "fmt_cmd": ["goimports"]
}
```
### 2.5. 安装govendor插件
首先下载：
```
go get -u github.com/kardianos/govendor
```
然后安装：
```
go install github.com/kardianos/govendor
```
检查你的govendor是否安装正确
```
$ govendor --version
v1.0.8
```
进入项目，执行初始化,可以生成vendor文件夹：
```
$ govendor init
```
将依赖添加进来，执行：
```
$ govendor add +external
```
更多命令以及使用，查看github：
```
https://github.com/kardianos/govendor
```
