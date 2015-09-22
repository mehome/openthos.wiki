最终实现目标：
==========
1. Android可以在基于Intel Skylake架构的桌面CPU＋intel h110/h170主板上正常运行
1. Android/windows双系统启动
1. Android-x86提供windows系统恢复功能

初步安排：
==========
1. 将windows+linux通过uefi的形式可以正常双系统启动
 
 - 了解uefi引导启动的相关设置配置需要
 
 - 相关分区的设置（esp分区中的文件内容,data分区共享等）
 
 - 对refind进行实际使用，在linux看恢复功能是否可以实现
 
 - 在qemu上进行实验，然后在真机上进行实验
  

  
2. 将android-x86进行配置修改等内容，并且使其可以与windows通过uefi引导启动
 
 - 理解android-x86 对android的修改，先从kernel开始分析　
 
 - 对android-x86源码进行编译，完成相关内核的配置
 
 - 实现从uefi进行引导双系统正常启动
 
 - 完成相关数据共享区等的分配实现

3. recovery app对恢复功能的实现（android-x86中）
 
 - 使用wimlib来实现系统还原的主要功能，同时recovery　app要实现从OEM网站（URL可配置）下载系统wim文件并展开的功能
 
 - android通过mount-nfsd-fuse配合脚本实现自动mount ntfs分区的功能
 
 - 写一个简单的windows脚本/程序，在用户把bootmanager设定覆盖的情况下（一般是重装了windows）通知uefi缺省仍然启动refind，使用windows bcdedit命令或者api
