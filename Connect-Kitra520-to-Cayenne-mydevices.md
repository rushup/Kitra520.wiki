##### 

## 1.0 Requirements
- Already followed the Getting started with Kitra520 guide
- An account at https://mydevices.com/cayenne/signup


## 1.0 Create the device

After the registration select "Build my own thing"


![](https://raw.githubusercontent.com/wiki/rushup/kitra/cayenne-res/cayenne-1.png)

![](https://raw.githubusercontent.com/wiki/rushup/kitra/cayenne-res/cayenne-2.png)


Import the node-red example [test_env_cayenne.json](https://github.com/rushup/node-red-contrib-kitra-examples/blob/master/V1/test_env_cayenne.json)

![](https://raw.githubusercontent.com/wiki/rushup/kitra/cayenne-res/cayenne-3.png)

Now edit the 'DATA INIT' node and the mqtt node with the credentials of cayenne.

You should get into the mydevices dashboard, select "New Device/Widget" and create the following custom widget:

- Channel: int_temp | Type: Temperature
- Channel: lux | Type: Luminosity
- Channel: pressure | Type: Pressure
- Channel: humidity | Type: Humidity

![](https://raw.githubusercontent.com/wiki/rushup/kitra/cayenne-res/cayenne-4.png)

## 4.0 DISCLAIMERS

Products and specifications discussed herein are for reference purposes only. All information discussed herein is provided on an "AS IS" basis, without warranties of any kind. This document and all information discussed herein remain the sole and exclusive property of Rush Up. No license of any patent, copyright, mask work, trademark or any other intellectual property right is granted by one party to the other party under this document, by implication, estoppel or other-wise. 
Rush Up products are not intended for use in life support, critical care, medical, safety equipment, or similar applications where product failure could result in loss of life or personal or physical harm, or any military or defense application, or any governmental procurement to which special terms or provisions may apply. For updates or additional information about Rush Up products, contact Rush Up office. All brand names, trademarks and registered trademarks belong to their respective owners.
Rush Up is a trademark of FAE srl and FAE++ srl.
