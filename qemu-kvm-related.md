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

## mesa 相关
### setup env
```
sudo apt-get build-dep mesa 
```
### related libs
 - http://glew.sourceforge.net/ need by mesa-demos
 - git://anongit.freedesktop.org/mesa/drm need by mesa
 - http://nouveau.freedesktop.org/wiki/InstallNouveau/
 - http://cgit.freedesktop.org/mesa/demos mesa-demos //need apt-get install libglew-dev

### 编译android-x86中的mesa
```
mmm -j8 --trace external/mesa/ 2>&1|tee /tmp/make.log
```

## kernel/initrd 相关
### 编译linux kernel及制作initrd
 - [编译linux kernel及制作initrd ( by quqi99 )](http://blog.csdn.net/quqi99/article/details/8546687)
 - https://github.com/chyyuu/tiny_linux_ChildIsTalent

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

### 加载ko
```
 # ls lib/modules/4.4.0-040400rc8-generic/kernel/drivers/gpu/drm/virtio/
virtio-gpu.ko
/ # modprobe virtio-gpu
[   63.943318] [drm] Initialized drm 1.1.0 20060810
# lsmod
virtio_gpu 53248 0 - Live 0xffffffffc00d3000
ttm 94208 1 virtio_gpu, Live 0xffffffffc0059000
drm_kms_helper 135168 1 virtio_gpu, Live 0xffffffffc0097000
sysimgblt 16384 1 drm_kms_helper, Live 0xffffffffc0090000
sysfillrect 16384 1 drm_kms_helper, Live 0xffffffffc0089000
syscopyarea 16384 1 drm_kms_helper, Live 0xffffffffc0082000
fb_sys_fops 16384 1 drm_kms_helper, Live 0xffffffffc007b000
drm 360448 3 virtio_gpu,ttm,drm_kms_helper, Live 0xffffffffc0000000
```