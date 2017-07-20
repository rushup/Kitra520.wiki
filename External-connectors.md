## PLUG THE DISPLAY

**Supported model**: [PA320320A](https://www.texim-europe.com/product/PA320320A-PTK)

1) Power off the Kitra520 board

2) Prepare the display and the Kitra520 board with Artik520 mounted

![display_s1](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/display_s1.jpg)

![display_s2](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/display_s2.jpg)

3) Gently plug the connector on the board

![display_s3](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/display_s3.jpg)

**Note**: The connector is not polarized, be sure to connect the display like in the picture or you will damage the display and the board.

## PLUG THE CAMERA

**Supported model**: [OV5640](https://www.leopardimaging.com/LI-OV5640-MIPI-AF.html)

1) Power off the Kitra520 board

2) Prepare the Kitra520 board and the camera

![camera_s1](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/camera_s1.jpg)

![camera_s2](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/camera_s2.jpg)

2) Gently plug the connector on the board

![camera_s3](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/camera_s3.jpg)

![camera_s3](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/camera_s4.jpg)

**Note**: The connector is not polarized, be sure to connect the display like in the picture or you will damage the display and the board.



## OTHER DEVICES

To connect external devices KITRA 520 has two side connectors, as show below:

**FUNCTIONAL NOTES ON EXPANSION CONNECTOR LINES**

-  Lines DOUT1-PWM/DOUT2/DOUT3/DOUT4-PWM have 330ohm internal resistor so maximum current per output is 10mA.
-  Lines DIN1/DIN2/DIN3/DIN4 have 330ohm series resistor and after those have 10kohm internal pull-up.
-  Lines ANI_1/ANI_2/ANI_3/ANI_4 have 10kohm pull down and don’t have protection series resistor, the lines are directly connected to the port pin of the microcontroller STM32F411.
-  I2C1\_SDA/I2C1_SCL have 2,2kohm internal pull up to 3,3V. This digital communication interface is connected to STM32F411 and to internal circuits also (LRA motor control, capacitive touch inputs, pressure sensor, humidity sensor, RGB LED controller, proximity sensors).

![](https://raw.githubusercontent.com/wiki/rushup/kitra/external-connectors-res/external-connectors.png)

**IMPORTAN NOTE 1**
*USART2 can be used as serial COM in boot mode for STM32F411 when BOOT0 pin is at 3,3V level after power on. If pin BOOT0 is low level (0V) after power on, USART2 can be used as normal serial COM. Please, don’t use this port for KITRA-COM firmware upgrade, follow the dedicated procedure using Samsung ARTIK 520 script. The specific process for MCU firmware upgrade in case of a new KITRA-COM release is defined by a specific document that can be found on: https://github.com/rushup/kitra520/wiki/Firmware-upgrade*

**IMPORTAN NOTE 2**
*All the multimedia devices need a kernel update to work. Please follow the [Patch kernel guide](https://github.com/rushup/Kitra520/wiki/Patch-kernel).*



For more information check the Kitra520 datasheet.