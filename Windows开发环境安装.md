# Windows安装

- ## 下载并安装[msys2](https://mirrors.tuna.tsinghua.edu.cn/msys2/distrib/i686/msys2-i686-20181211.exe)

- ## pacman 的配置

编辑 `C:/msys2/etc/pacman.d/mirrorlist.mingw32` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/mingw/i686`

编辑 `C:/msys2/etc/pacman.d/mirrorlist.mingw64` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/mingw/x86_64`

编辑 `C:/msys2/etc/pacman.d/mirrorlist.msys` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/msys/$arch`

编辑 `C:/msys2/etc/profile`,在末尾添加（将里面的asd替换成你的电脑用户名):

```shell
export GOROOT=/opt/go
export GOPATH=/home/asd/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
```

- ## 安装gtk2
在开始菜单中启动 `MSYS2 MinGW 32-bit`

输入并执行 `pacman -Sy` 刷新软件包数据。

输入并执行 `pacman -S mingw-w64-i686-gtk2 vim git`，安装gtk2及相关工具

- ## Go

下载并安装[Go](https://dl.google.com/go/go1.10.8.windows-386.msi)到`C:\msys2\opt`目录下