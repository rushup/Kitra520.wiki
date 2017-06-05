##### 

## 1.0 Requirements
- [Setup your IoT hub](https://catalog.azureiotsuite.com/docs?title=Azure/azure-iot-device-ecosystem/setup_iothub)

![](https://raw.githubusercontent.com/wiki/rushup/kitra/cayenne-res/azure-1.png)

![](https://raw.githubusercontent.com/wiki/rushup/kitra/cayenne-res/azure-2.png)


- [Provision your device and get its credentials](https://catalog.azureiotsuite.com/docs?title=Azure/azure-iot-device-ecosystem/manage_iot_hub)

![](https://raw.githubusercontent.com/wiki/rushup/kitra/cayenne-res/azure-3.png)

![](https://raw.githubusercontent.com/wiki/rushup/kitra/cayenne-res/azure-4.png)


- Install all the tools of the [Getting started guide](https://github.com/rushup/kitra520/wiki/Getting-started-with-Kitra520)
- Install **node-red-contrib-azureiothubnode** from the palette of Node-red

## 2.0 Create the device

Import the node-red example [test_env_azure.json](https://github.com/rushup/node-red-contrib-kitra-examples/blob/master/V1/test_env_azure.json)

![](https://raw.githubusercontent.com/wiki/rushup/kitra/cayenne-res/azure-5.png)

Click on the "Azure IoT Hub" node and fill "Connection string" with the one of the device you created in the provisioning step.

You may also select on of the following protocols:
- mqtt
- amqp
- http
- amqpWs


## 3.0 Run the example

By Clicling "Deploy" the application will start sending sensor data to Azure every 2 seconds.

You can monitor the events from Device Explorer

```
iothub-explorer login <iot-hub-connection-string>
iothub-explorer monitor-events <device name> --login <iot-hub-connection-string>
```

![](https://raw.githubusercontent.com/wiki/rushup/kitra/cayenne-res/azure-6.png)

We can also receive action, go to the Azure portal and select your device.
Write"LEDON" on the message body field and press "Send message"

![](https://raw.githubusercontent.com/wiki/rushup/kitra/cayenne-res/azure-7.png)

You will see the 4 leds on the Kitra board turning white.
Doing the same with "LEDOFF" will turn them off.

## 4.0 DISCLAIMERS

Products and specifications discussed herein are for reference purposes only. All information discussed herein is provided on an "AS IS" basis, without warranties of any kind. This document and all information discussed herein remain the sole and exclusive property of Rush Up. No license of any patent, copyright, mask work, trademark or any other intellectual property right is granted by one party to the other party under this document, by implication, estoppel or other-wise. 
Rush Up products are not intended for use in life support, critical care, medical, safety equipment, or similar applications where product failure could result in loss of life or personal or physical harm, or any military or defense application, or any governmental procurement to which special terms or provisions may apply. For updates or additional information about Rush Up products, contact Rush Up office. All brand names, trademarks and registered trademarks belong to their respective owners.
Rush Up is a trademark of FAE srl and FAE++ srl.
