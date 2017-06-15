## Software required
- Linux OS
- Fastboot tools [here](http://lifehacker.com/the-easiest-way-to-install-androids-adb-and-fastboot-to-1586992378)

## Steps

Download the lastest Artik image [here](https://developer.artik.io/downloads) and extract the *rootfs.tar.gz* file from the image. 

To do it mount the image and get it in the rootfs partition.

```
mkdir /media/artikimg
mount -o loop artik.img /media/artikimg
```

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


Now shutdown Artik and Kitra520 (if you are stuck just keep the user button pressed for around 8 seconds, until you hear the beep sound stopping) leaving the debug usb cable connected.

Plug the battery usb cable to the pc, this will be used as OTG to flash the new rootfs.

Power on Kitra520 by pressing the user button for 2 seconds and press ENTER to get into the u-boot prompt.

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

## DISCLAIMERS

Products and specifications discussed herein are for reference purposes only. All information discussed herein is provided on an "AS IS" basis, without warranties of any kind. This document and all information discussed herein remain the sole and exclusive property of Rush Up. No license of any patent, copyright, mask work, trademark or any other intellectual property right is granted by one party to the other party under this document, by implication, estoppel or other-wise. 
Rush Up products are not intended for use in life support, critical care, medical, safety equipment, or similar applications where product failure could result in loss of life or personal or physical harm, or any military or defense application, or any governmental procurement to which special terms or provisions may apply. For updates or additional information about Rush Up products, contact Rush Up office. All brand names, trademarks and registered trademarks belong to their respective owners.
Rush Up is a trademark of FAE srl and FAE++ srl.

