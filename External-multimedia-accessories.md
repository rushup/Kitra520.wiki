## PLUG THE DISPLAY

**Supported models**: [PA320320A](https://www.texim-europe.com/product/PA320320A-PTK), X163QLN01

1) Power off the Kitra520 board

2) Prepare the display and the Kitra520 board with Artik520 mounted

![display_s1](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/display-s1.png)

![display_s2](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/display-s2.png)

3) Gently plug the connector on the board

![display_s3](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/display-s3.png)

**Note**: The display connector is not polarized, pay attention to plug it into the board as indicated in the above picture, otherwise failure may occur.

To show an image run:

`ffmpeg -i /home/image.jpg -pix_fmt bgra -vf scale=320:320 -f fbdev /dev/fb0`


Other useful commands:

`echo -ne "\033[9;0]" >> /etc/issue  #d isable screen blank`

`echo 0 > /sys/class/graphics/fbcon/cursor_blink # disable console cursor`

`mplayer -vo fbdev2 -vf scale=320:320 /home/video.mp4 # play video`

## PLUG THE CAMERA

**Supported model**: [LI-OV5640-MIPI-AF](http://www.mouser.it/ProductDetail/Leopard-Imaging/LI-OV5640-MIPI-AF/?qs=sRA8YyvQ14tIDirQ3FwDLw==)

1) Power off the Kitra520 board

2) Prepare the Kitra520 board and the camera

![camera_s1](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/camera-s1.png)

![camera_s2](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/camera-s2.png)

2) Gently plug the connector on the board

![camera_s3](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/camera-s3.png)

![camera_s3](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/camera-s4.png)

**Note**: The camera connector is not polarized, pay attention to plug it into the board as indicated in the above picture, otherwise failure may occur.

**IMPORTAN NOTE**
*All the multimedia devices need a kernel update to work. Please follow the [Patch kernel guide](https://github.com/rushup/Kitra520/wiki/Patch-kernel).*

To take a picture run:

`fswebcam -d /dev/video100 -r 640x480 -p YUYV -S 50 --no-banner /home/image.jpg`

For more information check the Kitra520 datasheet.

## DISCLAIMERS

Products and specifications discussed herein are for reference purposes only. All information discussed herein is provided on an "AS IS" basis, without warranties of any kind. This document and all information discussed herein remain the sole and exclusive property of Rush Up. No license of any patent, copyright, mask work, trademark or any other intellectual property right is granted by one party to the other party under this document, by implication, estoppel or other-wise. 

Rush Up products are not intended for use in life support, critical care, medical, safety equipment, or similar applications where product failure could result in loss of life or personal or physical harm, or any military or defense application, or any governmental procurement to which special terms or provisions may apply. For updates or additional information about Rush Up products, contact Rush Up office. All brand names, trademarks and registered trademarks belong to their respective owners.

Rush Up is a trademark of FAE srl and FAE++ srl.
