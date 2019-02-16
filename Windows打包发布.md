# Windows打包发布

- ## 构建.exe文件

在msys2命令行里面，使用`go`命令将项目Build

```shell
go build -ldflags "-H windowsgui" main.go
```

- ## 带上动态库

下载并解压[打包好的动态库](http://files.git.oschina.net/group1/M00/06/87/PaAvDFxnohyAWOkSALpJttOc2Ls5771.7z?token=d26d745f865cc11d27568a5ef61d24dc&ts=1550295583&attname=faithtop-win32.7z)

然后把刚才导出的.exe文件放入解压目录下面的bin目录下，就可以发布了（不会出现动态库未找到的问题了）