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

### Variables

1. The first step is to import the different librairies used in the code:

          import win32service
          import win32serviceutil  
          import win32event
          import paho.mqtt.client as mqttClient
          import json
          import pymysql
          import mysql.connector

2. Then global variables are created to link the different methods:

          Connected = False
          broker_address= "127.0.0.1"
          port = 1883
          user = "root"
          password = ""
          hostname = 'localhost'
          username = 'iot'
          password = 'iot'
          database = 'iot'
          table_name = "acquisition" 


Attention: these variables are used for both SQL queries and MQTT management

### SQL management and queries

First thing is to prepare methods 

1. Standard procedure to establish a connection to the database

          def __init__(self):
               self.conn = mysql.connector.connect( host=hostname, user=username, passwd=password, db=database )
               self.conn.commit()
               self.cur = self.conn.cursor()

2. Merging global variable with sql queries and sending the message

          def add_del_update_db_record(self, sql_query, args=()):
               self.cur.execute(sql_query, args)
               self.conn.commit()
               return

3. Closing connection

           def __del__(self):
                self.cur.close()
                self.conn.close()

4. Injecting SQL in the database

           def sensor_Data_Handler(jsonData):
                json_Dict = json.loads(jsonData)

Splitting the attributes of a JSON:

                id_sensors = json_Dict['sensor_ID']
                date = json_Dict['timestamp']
                value = json_Dict['value']
                dimension = json_Dict['dimension']

Initializing connection to database

                dbObj = DatabaseManager()

                dbObj.add_del_update_db_record("INSERT INTO acquisition (id_sensors, date, value, dimension) values (%s,%s,%s, %s)",(id_sensors, date, value, dimension))

Closing connection

                del dbObj

### MQTT Procedure

1. Preliminary methods

          def on_connect(client, userdata, flags, rd):
               if rd == 0:
                   global Connected
                   Connected = True

          def on_message(client, userdata, message):
               sensor_Data_Handler(message.payload)

2. MQTT procedure

        def SvcDoRun(self):
                import servicemanager
                import paho.mqtt.client as mqttClient
                import time
                rc = None
                client = mqttClient.Client()
                client.on_connect= on_connect
                client.on_message= on_message
                client.connect(broker_address, port=port)
                while rc != win32event.WAIT_OBJECT_0:  
                    client.loop_start()
                    client.subscribe("labo/#")
                    rc = win32event.WaitForSingleObject(self.hWaitStop, 5000)
                client.disconnect()
                client.loop_stop()

3. Stopping the service

        def SvcStop(self):
            self.ReportServiceStatus(win32service.SERVICE_STOP_PENDING)
            win32event.SetEvent(self.hWaitStop)
  
******

## Running as a service

Juarez still has to do it.  