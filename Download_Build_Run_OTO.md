# Downloading the Source


    git clone https://github.com/openthos/OTO.git 
    cd OTO
    export PATH=$PATH:$PWD

    mkdir WORK_DIR
    cd WORK_DIR
    repo init -u https://github.com/openthos/OTO.git -b $branch
    eg: repo init -u https://github.com/openthos/OTO.git -b multiwindow
    repo sync


Where $branch is any branch name described in the list below.  

We have created different branches based on lollipop-x86 (required openjdk7):

    lollipop-x86
    multiwindow
    singlewindow

# Building openthos

    cd WORK_DIR
    source build/envsetup.sh
    lunch $target_build
    eg: lunch android_x86_64-eng
    m iso_img -j$P
    out directory: out/target/product/

# Run the system

## QEMU-KVM method  

    ${QEMU_PATH}/qemu-system-x86_64 \-enable-kvm \-m 1024 \-serial stdio \-cdrom  ${ANDROID_IMAGE_PATH}/android_x86_64.iso

## USB  
```
   prepare a usb disk
   insert usb disk to the developing machine where there is android_x86_64.iso

   # dd if={ANDROID_IMAGE_PATH}/android_x86_64.iso of=/dev/sdX

   insert the usb disk in target machine, boot target machine, follow the instruction in the screen
```
   