#Troubleshooting

* [[requestBuufer]]  
**keyword**: 4.4.0 rc4, crush, requestBuufer   
**descript**: 在4.4.0 rc4内核上，软件可以正常安装，却不能正常运行。尝试启动应用程序，不久就弹出对话框，告知程序崩溃。我们项目组在测试多个应用程序，观察得到的都是这个现象。后经过观测日志，发现崩溃处均有requestBuufer失败记录。 

* [[requestBuufer]]  
keyword: 4.4.0 rc4, crush, requestBuufer

### 同方笔记本T43/T45，EFI安装完成后，启动时出错无法进入系统

默认EFI安装会格式化分区为FAT格式，正确安装方式如下：

1. 电脑bios设置打开UEFI，打开CSM；

2. 电脑硬盘分区使用dos方案而非GTP;

3. U盘使用dd命令烧写android-x86.iso;

4. 安装时，不安装grub，安装uefi;

已在T45测试成功。
