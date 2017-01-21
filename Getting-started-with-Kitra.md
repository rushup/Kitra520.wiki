<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [1.0 BOARD REFERENCE](#10-board-reference)
- [2.0 FIRST STEPS](#20-first-steps)
  - [2.1 Hardware required](#21-hardware-required)
  - [2.2 Software required](#22-software-required)
  - [2.3 First setup](#23-first-setup)
- [3.0 COMMUNICATE WITH ARTIK](#30-communicate-with-artik)
  - [3.1 Setup guides needed](#31-setup-guides-needed)
  - [3.2 Node red configuration (Fedora)](#32-node-red-configuration-fedora)
- [4.0 WRITING YOUR OWN NODE-RED APPLICATION](#40-writing-your-own-node-red-application)
- [5.0 LED EXAMPLE](#50-led-example)
  - [5.1 Enable/Configure](#51-enableconfigure)
  - [5.2 Attach them](#52-attach-them)
  - [5.3 Configure serial port](#53-configure-serial-port)
  - [5.4 Set led color](#54-set-led-color)
  - [5.5 Trying it out](#55-trying-it-out)
  - [5.6 See kitra response](#56-see-kitra-response)
- [6.0 PREPARING ARTIK.CLOUD](#60-preparing-artikcloud)
- [7.0 SENSOR EXAMPLE](#70-sensor-example)
- [8.0 OTHER EXAMPLES](#80-other-examples)
- [9.0 FIRMWARE UPGRADE](#90-firmware-upgrade)
- [10.0 TURN OFF](#100-turn-off)
- [11.0 KNOW ISSUES](#110-know-issues)
- [12.0 NOTICES](#120-notices)
- [13.0 DISCLAIMERS](#130-disclaimers)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## 1.0 BOARD REFERENCE

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image1.1.jpg)

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image1.2.jpg)

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image1.3.jpg)

## 2.0 FIRST STEPS

### 2.1 Hardware required

-   Artik 520 IoT module with Fedora preloaded

-   Kitra board with battery

-   2 micro-usb cables

-   1 PC

-   Wi-Fi access point with internet connection

### 2.2 Software required

-   FT232 Virtual COM port driver (http://www.ftdichip.com/Drivers/D2XX.htm)

### 2.3 First setup

We recommend charging the battery of the kitra board before doing
anything.

The micro-usb reserved for charging is the one close to the battery
wires (indicated in the picture above as BATTERY USB).When the battery
is charged, battery LED will be off.

-  All micro-usb cables must be unplugged

-  Plug onto Kitra the Artik 520 IoT module.

-  Plug the antenna

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image1.5.jpg)

-  Plug the battery to the Kitra board

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image1.4.jpg)

-  Plug the micro-usb battery cable if you want to prevent discharging of the battery.

-  Push the power button on the Kitra for 2 seconds and then release it (you should hear a beep sound confirming that firmware has started).

-  Wait some seconds and then plug the debug micro-usb to a computer.

It's important to plug the debug usb cable AFTER you've powered on Kitra the first time or you won't be able to attach any terminal. If you did that just unplug and replug the usb cable.

## 3.0 COMMUNICATE WITH ARTIK

### 3.1 Setup guides needed

-   Guide for serial communication [*click here*](https://developer.artik.io/documentation/artik/getting-started/communicating-pc.html) (Press enter in the terminal to see if it is working).

If you don't see any virtual COM port avaiable, try installing "FT232 Virtual COM port driver" provided in the "Software required" paragraph.

If during the boot the system is stuck with an **"eth0: ff"** error, you have plugged an Artik  that has not been purchased with the Kitra board.
To fix the issue we need to replace the dtb file, check the [*Replacing the device tree via fastboot*](https://github.com/rushup/kitra520/wiki/Replacing-the-device-tree-via-fastboot) guide.

-   Guide for Wifi [*click here*](https://developer.artik.io/documentation/developer-guide/ethernet-wifi/wifi.html)

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image2.png)

### 3.2 Node red configuration (Fedora)

You need to install node, npm, node-red and node-red-contrib-kitra.
```
$ dnf update

$ dnf install node

$ dnf install npm

$ npm install -g node-red

$ npm install -g node-red-contrib-kitra
```

Node-red-kitra is a node-red extenson to demonstrate kitra-com
communication. Artik communicates with Kitra through a serial protocol
(kitra-com) with NMEA-style protocol. For more informations check the
Kitra-COM document.

Check your ip address with *ifconfig wlan0* and write it down.

Now start node-red:
```
$ node-red
```
*If you want to stop it, press ctrl-c*

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image3.png)

Open a browser and write in the url bar the address you writed down
before, adding :1880 in the end.

You should see something like this:

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image4.png)

If you already know Node-RED you should notice that new nodes where
added in the list, under kitra\_input and kitra\_output category.

## 4.0 WRITING YOUR OWN NODE-RED APPLICATION

After the installation of the node-red-contrib-kitra package, you will
see at the left side panel a list of kitra nodes. Those help you parsing
the communication to the KITRA board.

Kitra communicates with Artik through the serial-based KITRA-COM
protocol, so the node-red module will create a string to send through
the serial port or accept a string as input providing parsing and
checksum calculations.

Node-red already has a module for handling serial communication, so you
should use it to redirect output or input of Kitra nodes.

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image5.png)

As you can see, nodes split in three categories:

-   *Kitra input: nodes used to handle Kitra to Artik messages*

-   *Kitra output: nodes used to handle Artik to kitra messages*

-   *Kitra utility: not used for messages, may help to handle some
    sensor-typical calculations *

*(Ex. adc conversion for ntc)*

To communicate with a peripheral those are usually the step to follow:

-   Enable the peripheral

-   Configure the peripheral

-   Read/Set the peripheral value

With some peripheral is also possible to configure notifications, by
configuring notification you will not need any additional reading
command.

## 5.0 LED EXAMPLE

### 5.1 Enable/Configure

Drag into the flow an inject node, an output kitra enable node (in this
example we are using a node used to enable a single rgb led) and a
serial output node.

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image6.png)

Note: inject nodes let your start a program cycle

### 5.2 Attach them

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image7.png)

### 5.3 Configure serial port

Double click on the serial node and configure it like this

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image8.png)

Note: /dev/ttySAC3 should be the default serial port used to communicate
with kitra, if you find issues try to check wich serial ports are
available in your Artik module

### 5.4 Set led color

*There is no configuration for this peripheral, skipping to set its
value (that will allow us to set the color too)*

Drag another inject node and the led\_rgb\_set node and attach
everything together:

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image9.png)

Double click led\_rgb\_set node

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image10.png)

Inset any 24bit hex color in the Color field and a value from 0 to 100
for the intensity field.\
Leave autostart as enabled and press Ok.

### 5.5 Trying it out

Press the Deploy button on the top-right of the screen.

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image11.png)

Now click the button of the first inject node:

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image12.png)

Doing so, you will enable an rgb led but you will see nothing.

Press now the other inject module and see what happens.

### 5.6 See kitra response

Kitra answers to every command with a response or an acknowledge, to see
it add a serial input node and a debug node:

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image13.png)

Note: remember to configure the serial input too, like the serial output

Re-deploy your flow and see kitra’s responses in the debug tab:

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image14.png)

Receiving temperature, proximity or other values from Kitra the
procedure is very similar, instead to attach the serial port input node
to a debug node, attach it to a kitra input node instead.

You will be able to see an example in the next chapter, showing you how
to read a sensor value from Kitra and sending it to the Artik cloud.

## 6.0 PREPARING ARTIK.CLOUD

Before proceeding with the next example, we need to configure our artik
cloud account.

Follow the artik cloud tutorial: [*click here*](https://developer.artik.io/documentation/advanced-concepts/mqtt/color-mqtt-client.html)

To create a manifest compatible with the next demo, create a new field
called “prox1”.

## 7.0 SENSOR EXAMPLE

Create the following flow:

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image15.png)

As you can see it is very similar to the led example, the main
difference is that serial input node is plugged to the
prox\_lux\_get\_prox node.

This node uses the Kitra-COM message and outputs a clean proximity
value.

Try to run it by pressing on the first inject node, and then the second.

You should see in the debug tab the proximity value in millimeters.

Put your hand on the top of the kitra board and send again the read
command, you will see that it has a lower value.

**Connecting to artik.cloud:**

1)  Remove the debug node

2)  Drag a function node and attach it to the prox\_lux\_get\_prox node

3)  Double click on the function node, put the following code:

*msg.headers = { *

*"Content-Type": "application/json", *

*"Authorization": "Bearer \[YOUR\_DEVICE\_ID\]" *

*};*

*msg.payload = {"data": *

*{"prox1": msg.payload}, *

*"sdid": "\[YOUR\_ID\]", *

*"type": "message" *

*};*

*return msg;*

1)  Press ok

2)  Drag an http request node and attach it to the function node

![](https://raw.githubusercontent.com/wiki/rushup/kitra/getting-started-res/image16.png)

1)  Double click on the http request module, and fill the url filed
    with:

*https://api.artik.cloud/v1.1/messages*

1)  Now every proximity value received will be sent to artik.cloud

Note: you can issue automatic reading by double clicking on the inject
node of the reading and setting the “Repeat” field to “interval”.

## 8.0 OTHER EXAMPLES

You can find other node-red examples [here](https://github.com/rushup/node-red-contrib-kitra-examples).

If you prefer C or other languages check this library: [kitra-com-lib](https://github.com/rushup/kitra-com-lib).

## 9.0 FIRMWARE UPGRADE

You may also be intrested in upgrading the to the lastest Kitra firmware, check the [*Firmware upgrade*](https://github.com/rushup/kitra520/wiki/Firmware-upgrade) guide.

## 10.0 TURN OFF

1.  To turn off Artik you must send the command *shutdown now* (via terminal or ssh for example)

2.  To turn off Kitra push the power button for 8 seconds until you hear the beep sound stopping. If you hear a double-beep that means you released the button too soon.

## 11.0 KNOW ISSUES

-   If you plug the device before turning on the kitra, you see no data
    coming from the Artik. In these case, you need to unplug the
    micro-usb, wait some seconds, plug again and restart the
    serial terminal session.

## 12.0 NOTICES

- The battery connector mounted on KITRA board is the Molex Pico-EZmate™ type. The connection has durability (mating cycles max) of maximum 10 cycles then use ON/OFF button for power off KITRA instead of unplug the battery.

- The USB battery charger embedded in the KITRA 520 generate 400mA of constant current during the charging phase then consider this for active state power consumption analysis and for other battery selection (in case you want to use another battery)

- Lithium battery pack must be protected by external housing of the final product which KITRA board will be used

## 13.0 DISCLAIMERS
Products and specifications discussed herein are for reference purposes only. All information discussed herein is provided on an "AS IS" basis, without warranties of any kind. This document and all information discussed herein remain the sole and exclusive property of Rush Up. No license of any patent, copyright, mask work, trademark or any other intellectual property right is granted by one party to the other party under this document, by implication, estoppel or other-wise.
Rush Up products are not intended for use in life support, critical care, medical, safety equipment, or similar applications where product failure could result in loss of life or personal or physical harm, or any military or defense application, or any governmental procurement to which special terms or provisions may apply. For updates or additional information about Rush Up products, contact Rush Up office. All brand names, trademarks and registered trademarks belong to their respective owners.
Rush Up is a trademark of FAE srl and FAE++ srl.