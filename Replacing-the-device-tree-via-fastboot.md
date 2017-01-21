## Software required
- Fastboot tools [here](http://lifehacker.com/the-easiest-way-to-install-androids-adb-and-fastboot-to-1586992378)

## Steps

The lastest Artik image may get stuck with **"eth0: ff"** error during the system boot, to fix it we need to remove the ethernet controller from the device tree (ax88796c).

Download a fixed pre-build device tree [here](https://raw.githubusercontent.com/wiki/rushup/kitra/replacing-the-device-tree-via-fastboot-res/exynos3250-artik5-patched-kitra.dtb).

Now shutdown Artik and Kitra (if you are stuck just keep the user button pressed for around 8 seconds, until you hear the beep sound stopping) leaving the debug usb cable connected.

Plug the battery usb cable to the pc, this will be used as OTG to flash the new device tree.

Power on Kitra by pressing the user button for 2 seconds and press ENTER to get into the u-boot prompt.

![](https://raw.githubusercontent.com/wiki/rushup/kitra/replacing-the-device-tree-via-fastboot-res/u-boot-prompt.png)

type *fastboot*

![](https://raw.githubusercontent.com/wiki/rushup/kitra/replacing-the-device-tree-via-fastboot-res/u-boot-fastboot.png)


On linux:
```
sudo fastboot flash dtb *path_downloaded_dtb*
```

On windows:
```
cd %SystemDrive%\adb
fastboot flash dtb *path_downloaded_dtb*
```

Reference:

https://developer.artik.io/documentation/developer-guide/update-image/usb-update.html (you don't need to flash zImage and modules).

