# Data layer deployment process

There are a few prerequisites to have a functional data layer. 

## Preparing communication brokers 

The whole tutorial can be found on this page: [Deploy a Mosquitto Server](https://github.com/pierrep67/IoTPlatform/wiki/Deploy-a-Mosquitto-Server)

This is not the only communication protocole existing; however it has been decided to use the MQTT technology as it was easier to implant. 

Please remember to open the emitting port of the slave machine (in our case Raspberry Pi). 

## Preparing data reception

The goal here isn't just to build up a database, but to make sure that it is ready to run as a service. 

That is why we chose to work with MySQL Workbench. The whole tutorial is on this page: [How to build a MySQL Workbench Database](https://github.com/pierrep67/IoTPlatform/wiki/How-to-build-a-MySQL-Workbench-Database)


You are now ready work on the interactions between the broker and the database. 

******

The entire code for production can be found here: [iot_datalayer.py](https://github.com/pierrep67/IoTPlatform/blob/2018-2019/iot_datalayer.py)

## Code explanation

1. The first step is to import the different librairies used in the code:

`import win32service`

`import win32serviceutil`
  
`import win32event`

`import paho.mqtt.client as mqttClient`

`import json`

`import pymysql`

`import mysql.connector`

2. Then global variables are created to link the different methods:

`Connected = False` 

`broker_address= "127.0.0.1"` 

`port = 1883` 

`user = "root"` 

`password = ""` 

`hostname = 'localhost'` 

`username = 'iot'` 

`password = 'iot'` 

`database = 'iot'` 

`table_name = "acquisition"` 

          Attention: these variables are used for both SQL Database connection and MQTT reception



