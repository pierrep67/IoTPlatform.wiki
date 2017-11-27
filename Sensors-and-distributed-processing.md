* Resources on Sensors and distributed processing
* Tutorial

# 1. Material required
- Arduino mega board with cable 
- DHT11 sensor
- MQ-2 sensor
- LCD display
- Wires
- Computer

# 2. Software required
- Arduino software 
- DHT library
- LiquidCrystal_I2C library

Firstly, you have to downland the DHT and LiquidCrystal_I2C libraries. The LiquidCrystal library is straightforward available under Arduino: Croquis > Inclure une bibliothèque > Gérer les bibliothèques > LiquidCrystal_I2C. 

# 3. Programming
First of all, you have to download the DHT library.

As a first step, include the DHT library. Then, define the pin where we will wire the pin data from the sensor. In our case, we will use the PWM 8 of the Arduino mega board. After that, define the type of DHT sensor. Indeed, there are two types of DHT sensors: DHT11 and DHT12. In this project, we will use the DHT11. Finally, declare the sensor with the DHT pin and DHT type as parameters.

Then, in the void setup, we will start the sensor.In the void loop, we will recover the data from the sensor. The variables h and t represent the humidity and the temperature. Thus, both of these variables are integers. The dht.readHumidity() function will read the humidity, and, the dht.readTemperature() will read the temperature (in Celsius degree by default value).

We will finally print the results.

Then, just compile the code and check if there are any errors.

<a target="_blank" href="http://www.hostingpics.net" title="Hebergeur d'image"><img src="https://img4.hostingpics.net/pics/627898Capturedcran20171024114142.png" border="0" alt="Hebergeur d'image" /></a>

# 4. Wires
We will now power the DHT11 sensor and recover the data (temperature and humidity).
To do that, we have to wire the three pins of the DHT11 sensor: - Ground to the ground of the Arduino
- Vcc to the 5V
- Data to the pin 8 PWM
When the sensor is well powered, the red led should light up.

Then, wire the Arduino mega board the computer and upload the code.

<a target="_blank" href="http://www.hostingpics.net" title="Hebergeur d'image"><img src="https://img4.hostingpics.net/pics/344788Capturedcran20171024113613.png" border="0" alt="Hebergeur d'image" /></a>

# 5. Visualize the data
Once the code uploaded on the Arduino mega board, just start the monitor. You should have results like that:

<a target="_blank" href="http://www.hostingpics.net" title="Hebergeur d'image"><img src="https://img4.hostingpics.net/pics/791394Capturedcran20171114211252.png" border="0" alt="Hebergeur d'image" /></a>