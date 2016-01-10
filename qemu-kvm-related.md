#与qemu/kvm相关的信息

## qemu相关
###编译/安装qemu
 - http://qemu-project.org/Hosts/Linux

```
sudo apt-get install git libglib2.0-dev libfdt-dev libpixman-1-dev zlib1g-dev
sudo apt-get install git-email
sudo apt-get install libaio-dev libbluetooth-dev libbrlapi-dev libbz2-dev
sudo apt-get install libcap-dev libcap-ng-dev libcurl4-gnutls-dev libgtk-3-dev
sudo apt-get install librbd-dev librdmacm-dev
sudo apt-get install libsasl2-dev libsdl1.2-dev libseccomp-dev libsnappy-dev libssh2-1-dev
sudo apt-get install libvde-dev libvdeplug-dev libvte-2.90-dev libxen-dev liblzo2-dev
sudo apt-get install valgrind xfslibs-dev 
sudo apt-get install libnfs-dev libiscsi-dev
cd qemu
mkdir -p bin/debug/native
../../../configure --target-list=x86_64-softmmu --enable-debug
make -j8
```
## kvm相关

## 编译linux kernel及制作initrd
 - [编译linux kernel及制作initrd ( by quqi99 )](http://blog.csdn.net/quqi99/article/details/8546687)

在ramdisk目录下，建立了所需文件后，可通过如下命令生成ramdisk
```
cd ramdisk
find . -print0 | cpio --null -ov --format=newc | gzip -9 > ../initrd-new3.img.gz
```
## 运行kernel 
### 只运行kernel
```
./qemu/bin/debug/native/x86_64-softmmu/qemu-system-x86_64 -kernel ./linux-image/boot/vmlinuz-4.4.0-040400rc8-generic -append "console=ttyS0" -serial stdio
```
### 运行kernel+ramdisk
```
./qemu/bin/debug/native/x86_64-softmmu/qemu-system-x86_64 -enable-kvm -kernel ./linux-image/boot/vmlinuz-4.4.0-040400rc8-generic -initrd ./qemu_debug_linux/rootfs_64.img.gz -append "root=/dev/ram rdinit=/sbin/init console=ttyS0" -serial stdio
```