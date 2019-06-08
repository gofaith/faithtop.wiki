# Windows安装

## 目录

- [手动安装msys2](#%E6%89%8B%E5%8A%A8%E5%AE%89%E8%A3%85msys2)
- [直接下载打包好的msys2](https://pan.baidu.com/s/1w4YRt00K1Vs9tuMcED8Yuw)

---

# 手动安装msys2

- ## 下载并安装[msys2](https://mirrors.tuna.tsinghua.edu.cn/msys2/distrib/i686/msys2-i686-20181211.exe)

- ## msys2的配置

编辑 `C:/msys2/etc/pacman.d/mirrorlist.mingw32` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/mingw/i686`

编辑 `C:/msys2/etc/pacman.d/mirrorlist.mingw64` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/mingw/x86_64`

编辑 `C:/msys2/etc/pacman.d/mirrorlist.msys` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/msys/$arch`

编辑 `C:/msys2/etc/profile`,在末尾添加（将里面的asd替换成你的电脑用户名):

```shell

export GOROOT=/usr/local/go
export GOPATH=/home/asd/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/mingw32/lib/pkgconfig
```

- ## 安装gtk2
在开始菜单中启动 `MSYS2 MinGW 32-bit`

输入并执行 `pacman -Sy` 刷新软件包数据。

输入并执行 `pacman -S mingw-w64-i686-gtk2 vim git pkg-config gcc`，安装gtk2及相关工具

- ## Go

下载并安装[Go](https://dl.google.com/go/go1.10.8.windows-386.msi)到`C:\msys2\user\local\go`目录下

- ## 安装faithtop

在msys2命令行里面输入`go get -v github.com/gofaith/faithtop`，然后执行