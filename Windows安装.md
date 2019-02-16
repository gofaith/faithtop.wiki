# Windows安装

- 下载并安装[msys2](https://mirrors.tuna.tsinghua.edu.cn/msys2/distrib/i686/msys2-i686-20181211.exe)

- pacman 的配置

编辑 `C:/msys2/etc/pacman.d/mirrorlist.mingw32` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/mingw/i686`

编辑 `C:/msys2/etc/pacman.d/mirrorlist.mingw64` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/mingw/x86_64`

编辑 `C:/msys2/etc/pacman.d/mirrorlist.msys` ，在文件开头添加：

`Server = https://mirrors.tuna.tsinghua.edu.cn/msys2/msys/$arch`


- 在开始菜单中启动 `MSYS2 MinGW 32-bit`

输入 `pacman -Sy` 刷新软件包数据。

