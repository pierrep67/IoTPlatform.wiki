* Resources on Sensors and distributed processing
* Tutorial

# 1. Material required
- Arduino mega board with cable 
- DHT11 sensor
- MQ-2 sensor
- LCD display
- Bi-color led (red/green)
- Wires
- Computer

# 2. Software required
- Arduino software 
- DHT library
- LiquidCrystal_I2C library

Firstly, you have to downland the DHT and LiquidCrystal_I2C libraries. The LiquidCrystal library is straightforward available under Arduino: Croquis > Inclure une bibliothèque > Gérer les bibliothèques > LiquidCrystal_I2C. The DHT library is available on this internet link:
- https://github.com/adafruit/DHT-sensor-library

# 3. Programming
As a first step, include the DHT and LiquidCrystal_I2C libraries. Then, you will define the pin where the data from the DHT sensor will be transmit (pin 8 of the PWM). You also have to define the type of DHT sensor. Indeed, there are two types of DHT sensors: DHT11 and DHT12. In our case, it is a DHT11 sensor. You will after that parameter the size of the LCD display (16 x 2) and the DHT sensor. Then, you have to define two variables: R and G, which are both integer. These variables represent the two colors of the bi-color led. The variable R will be wire to the pin 9 of the PWM, and the variable G to the pin 10 of the PWM. 

Then, in the void setup, we will start the DHT sensor and the lcd display. Hence, you have to define the two variables R and G as outputs. Set up the variable R at 0 and the variable G at 250. Indeed, at the beginning the bi-color led will be green and if the sensors detect some problems, the red color will switch on. We will see this part just after.

In the void loop, we will recover the data from the sensors. The variables h and t represent the humidity and the temperature recover from the DHT11 sensor. The variable smoke represents the presence of smoke in the room. This variable is an uncalibrated number. More the presence of smoke is important, more this number is high. Thus, both of these variables are integers. We will use three functions:
- dht.readHumidity(): recover the humidity in percentage
- dut.readTemperature(): recover the temperature in Celsius degrees
- analogRead(): recover the number that represents the presence of smoke

Then, we will print the humidity and the temperature on the LCD display. Moreover, we will also print the humidity, temperature and smoke on the monitor. Indeed, the number represents the presence of smoke in the room is not really useful, that is why we won't print it on the LCD display. 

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