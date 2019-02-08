# Raspberry MQTT Tutorial

## Mosquitto installation

[Here is a tutorial to install mosquitto on your machine.](https://github.com/pierrep67/IoTPlatform/wiki/Deploy-a-Mosquitto-Server)

## MQTT Tutorial
Download and install MQTTLens from [here](https://chrome.google.com/webstore/detail/mqttlens/hemojaaeigabkbcookmlgmdigohjobjm). To use it with Mosquitto.

Open the application to connect the broker thanks to its IP address. 
![](https://zupimages.net/up/19/06/jh72.png)
You need to click on the settings menu.

Then fill the blanks like this (with your own IP adress).
![](https://zupimages.net/up/19/06/fvpy.png)

And define the topic where you want to publish your information. 
![](https://zupimages.net/up/19/06/4h8r.png)

Now you can read the data in Json format or in text message.


## The code on the Raspberry Pi -- _send_data.py_

Write the python code on the Raspberry to import the data from the sensor. Then we will have access to these information on the server.
 
The development of the code is the next one (main code lines).
-	Define the Arduino port
-	Define the broker’s IP address
-	Read and treat the sensor’s data

![](https://zupimages.net/up/19/06/kpqy.png)

Now, you can launch the program by running the Python code.