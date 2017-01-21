## Software required
- Fastboot tools [here](http://lifehacker.com/the-easiest-way-to-install-androids-adb-and-fastboot-to-1586992378)

## Steps

Download the lastest Artik image [here](https://developer.artik.io/downloads) and extract the *rootfs.tar.gz* file from the image, you can find it by opening the image with an archive manager and opening the third nested image (2.img).

Run
```
dd if=/dev/zero of=rootfs.img bs=512 count=3500000
mkfs.ext4 rootfs.img
sudo mkdir /media/image
sudo mount -o loop rootfs.img /media/image
```
Now copy all the content of the *rootfs.tar.gz* archive into that device.
```
sudo umount -l /media/image
```


Now shutdown Artik and Kitra (if you are stuck just keep the user button pressed for around 8 seconds, until you hear the beep sound stopping) leaving the debug usb cable connected.

Plug the battery usb cable to the pc, this will be used as OTG to flash the new device tree.

Power on Kitra by pressing the user button for 2 seconds and press ENTER to get into the u-boot prompt.

![](https://raw.githubusercontent.com/wiki/rushup/kitra/replacing-the-device-tree-via-fastboot-res/u-boot-prompt.png)

type *fastboot*

![](https://raw.githubusercontent.com/wiki/rushup/kitra/replacing-the-device-tree-via-fastboot-res/u-boot-fastboot.png)


On linux:
```
sudo fastboot flash rootfs rootfs.img
```

On windows:
```
cd %SystemDrive%\adb
fastboot flash rootfs rootfs.img
```

Reference:

https://developer.artik.io/documentation/developer-guide/update-image/usb-update.html

