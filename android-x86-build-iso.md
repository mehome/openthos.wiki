
##源码版本

本文档基于对陈老师下载的Android-x86-4.4版本及内核进行编译的过程撰写。其余版本不保证效果。


##环境搭建

Android-x86的编译在Android编译的基础少还需要一些其余工具。编译过程中若缺少工具会得到错误提示，根据提示对工具进行补全即可。另外Android需要Oracle或者Sun版本的JDK1.6进行编译。其他版本的JDK均不可用。


##事前准备

将源码进行解压。不知是否源码问题，我初次编译系统在提示工具不全的同时也提示了对在kernel目录下执行make mrproper指令进行目录清空。之后的具体步骤可以参考http://www.android-x86.org


##编译

和官方android编译类似，首先执行
source build/envsetup.sh

之后执行lunch命令选择编译的目标版本。

之后执行编译指令
make iso_img -jX
*根据对bootable/newinstall目录下Android.mk文件的考察，理论上可以通过使用efi_img替换iso_img使得生成的镜像具备efi启动支持。这点还没有进行尝试。
*如果已经有编译好的内核或者想要对内核编译的config进行更改则可以使用不同的指令来规定这些内容。具体可以参考Android-x86网站上kernel custom部分

##制作U盘启动
可以使用Android-x86上提供的工具。也可以使用工具rufus，两者相比前者烧录速度更快，后者提供烧录DD镜像的选项。另外按照Android-x86官网的叙述，使用Linux中的DD工具直接烧录镜像也是可以的，可以酌情选择方法。


##遇到的问题

-编译内核

编译内核的时候遇到了以下问题：

1. 编译 drivers/gpio/gpio-valleyview2.c　出错
解决方法：
```c
#include <gpiolib.h>
```
修改为
```c
//#include <gpiolib.h>
#include "gpiolib.h"
```
2. drivers/net/wireless/brcm80211/brcmfmac/内多个文件的编译错误
解决方法：错误发生原因在于sdio.h这个文件与其他文件版本不符。其他文件使用的均为Linux4.1.x版本的定义内容，但该文件仍保持Linux4.0.8版本的内容。通过查阅源码，将该文件与Linux4.1版本的文件进行对比，将内容进行修改使之与4.1版本保持一致即可编译通过。

-生成ISO

安装 squashfs-tools可以减少iso size  
sudo apt-get install squashfs-tools

用于支持usb boot  
sudo apt-get install syslinux-utils

我一共进行了三次ISO的编译最初一次使用了编译好的kernel并使用prebuilt命令对kernel进行指定并编译。生成的ISO无法进入live系统，也无法进行安装。初步判断是kernel的问题。

第二次编译使用了android-x86_usr版本作为编译目标，生成的ISO镜像可以进入系统和进行安装。但不管是live系统还是安装好的系统均在进入系统后即呈现无响应状态，任何按键均无反应。初步判断为编译目标选择上出了问题。

第三次在对编译系统进行彻底初始化（在主目录使用make clean，在kernel目录使用make mrproper）后通过一次make完成对系统和kernel的编译并以android-x86_eng为目标生成iso。这次生成的iso在安装和live系统上都没有问题，安装完成的系统除去部分部件无法驱动大多数功能都能够实现，今后会对make成功和失败的原因中再作探讨。



## 在ubuntu 15.04 x86-64上实验 android-x86-5.1.1+kernel-4.0.9（陈渝）
源码是从sf上取得
--------------------
mkdir android-repo  
cd android-repo  
repo init -u git://gitscm.sf.net/gitroot/android-x86/manifest -b lollipop-x86 
repo sync 

开始配置
--------------------
自己的配置
cd ..  
. ./chysetenv.sh  
  
export PATH=/backup/android-related/git-repo:$PATH  
export USE_CCACHE=1  
export CCACHE_DIR=/backup/android-related/ccache  
/backup/android-related/android-repo/prebuilts/misc/linux-x86/ccache/ccache -M 30G  
  
export ANDROID_PRODUCT_OUT=/backup/android-related/android-repo/out/target/product/generic  
export EMULATOR_X86=/backup/android-related/android-repo/prebuilts/android-emulator/linux-x86_64  
ANDROID_PRODUCT_OUT_BIN=/backup/android-related/android-repo/out/host/linux-x86/bin  
export PATH=$PATH:$ANDROID_PRODUCT_OUT_BIN:$ANDROID_PRODUCT_OUT:$EMULATOR_X86  

这是为之前AOSP准备的，现在部分内容其实没用，比如EMULATOR_X86，也许就前面4行有用

开始编译了
--------------------
cd android-repo  
source build/envsetup.sh  
lunch android-x86-eng #选择10 x86-32 系统  
make -j16 iso_img  

就完成了！ 可以直接用virtualbox使用生成的img，在不安装模式下是可以基本正常工作的。

定制内核
---------------------
make -C kernel O=/backup/android-related/android-repo/out/obj2 ARCH=x86 android-x86_defconfig #选择缺省android-x86配置  
make -C kernel O=/backup/android-related/android-repo/out/obj2 ARCH=x86 android-x86_defconfig  
make -C kernel O=/backup/android-related/android-repo/out/obj2 ARCH=x86 menuconfig #可以自己做些定制  
make -C kernel O=/backup/android-related/android-repo/out/obj2 ARCH=x86 -j16  #编译成功内核  

注意：
DO NOT make in kernel/ directly. If you do so, try  
$ make -C kernel distclean  
$ rm -rf $OUT/obj/kernel   


用qemu-system-i386测试  
----------------------
1 qemu-system-i386 -m 2G -cdrom /backup/android-related/android-repo/out/target/product/x86/android_x86.iso -serial stdio >/backup/temp/logq


2 qemu-system-i386 -kernel kernel -cdrom android_x86.iso  -append "initrd=/initrd.img root=/dev/ram0  console=ttyS0 androidboot.hardware=android_x86 DEBUG=2 SRC= DATA=" -no-reboot  -serial stdio
kernel是编译出来的内核


3 qemu-system-i386 -kernel kernel -cdrom android_x86.iso -initrd  /home/chyyuu/develop/xly_qemu_debug_linux/rootfs_32.img.gz -append "root=/dev/ram rdinit=/sbin/init console=ttyS0" -no-reboot  -serial stdio

对kernel-4.3的测试，在qemu中，没有看到QEMU-CDROM, 所以没法找到cdrom, 之后参考  
https://wiki.gentoo.org/wiki/CDROM  
https://bbs.archlinux.org/viewtopic.php?id=99127  
https://www.suse.com/documentation/sles-12/book_virt/data/cha_qemu_running_devices.html  

增加了config中的选项，具体可以参考4.3的android-x86_defconfig.chy1和chy2的区别。  
然后，就可以识别到QEMU CDROM了，就可以采用1的方式到shell了！


生成的iso的grub.cfg（真实名字是isolinux.cfg）的内容
-----------------------
default vesamenu.c32  
timeout 600  
  
menu background android-x86.png  
menu title Android-x86 Live & Installation CD 5.1-rc1  
menu color border 0 #ffffffff #00000000  
menu color sel 7 #ffffff00 #ff000000  
menu color title 0 #ffffffff #00000000  
menu color tabmsg 0 #ffffffff #00000000  
menu color unsel 0 #ffffffff #00000000  
menu color hotsel 0 #ffffff00 #ff000000  
menu color hotkey 7 #ffffff00 #00000000  

label livem  
	menu label Live CD - ^Run Android-x86 without installation  
	kernel /kernel  
	append initrd=/initrd.img root=/dev/ram0 androidboot.hardware=android_x86 quiet SRC= DATA=  
  
label vesa  
	menu label Live CD - ^VESA mode  
	kernel /kernel  
	append initrd=/initrd.img root=/dev/ram0 androidboot.hardware=android_x86 quiet nomodeset vga=788 SRC= DATA=  
  
label debug  
	menu label Live CD - ^Debug mode  
	kernel /kernel  
	append initrd=/initrd.img root=/dev/ram0 androidboot.hardware=android_x86 vga=788 DEBUG=2 SRC= DATA=  

label install  
	menu label Installation - ^Install Android-x86 to harddisk  
	kernel /kernel  
	append initrd=/initrd.img root=/dev/ram0 androidboot.hardware=android_x86 INSTALL=1 DEBUG=  


用qemu-system-x86_64测试
========================
UEFI 模式
--------
qemu-system-x86_64 -enable-kvm -m 4G -bios OVMF.fd -hdb android_x86_64.img -vga std -serial stdio

BIOS 模式
--------
qemu-system-x86_64 -enable-kvm -m 4G -cdrom android_x86_64.iso -vga std -serial stdio


VESA mode  
--------
qemu-system-x86_64 -enable-kvm -m 4G -bios OVMF.fd -hdb android_x86_64.img -vga std -serial stdio
kernel 参数  
  nomodeset vga=788   即800x600:16bpp  
  console=ttyS0  用串口交互  

