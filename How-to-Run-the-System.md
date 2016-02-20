# How to Run the System

## QEMU method
### run iso img
```
${QEMU_PATH}/qemu-system-x86_64 \
	-m 1024 \
	-serial stdio \
	-cdrom  ${ANDROID_IMAGE_PATH}/android_x86_64.iso
```