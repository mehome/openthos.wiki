#OTO编译环境搭建指南

## 代码下载／提交使用说明书
### git命令三部曲

１.初始化并克隆manifest

`repo init -u git://192.168.0.185/lollipop-x86/manifest.git -b multiwindow`

2.下载代码（同步代码）

`repo sync`

3.创建并切换分支

`repo start multiwindow --all `