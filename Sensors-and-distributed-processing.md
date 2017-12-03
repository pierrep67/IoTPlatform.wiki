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

Then, we will print the result. On the LCD display, we will only print the humidity and the temperature. Indeed, there is no use to print the number which represents the presence of smoke in the room. However, on the monitor, we will print the humidity, temperature and the smoke. 

We will use these three variable in order to switch on the bi-color led in green or in red. First of all, we have to define some standards:
- the temperature must be comprised between 18°C and 22°C
- the presence of smoke must be inferior or equal than 360

So, we will switch on green the bi-color led if the temperature is comprised between 18°C and 22°C and if the smoke is inferior or equal than 360. In other case, we will switch on red the bi-color led. To do that, we will use 2 if conditions. 
- In the first if condition, the temperature is comprised between 18°C and 22°C and the smoke is inferior or equal to 360. We will set up a 0 the variable R (red) and set up at 250 the variable G (green). After that, we will use the delay function, delay(1000): it will check every second the condition and change or not the color of the bi-color led. 
- In the second if condition, the temperature is or more or equal than 23 °C or less or equal than 17°C or the smoke is higher than 250. In this case, we will set up at 250 the variable R and set up at 0 the variable G. Hence, we will use the same delay function with the same parameters.

Then, just compile the code and check if there are any errors.

*The code is available into the "code" section.

# 4. Wires
We will now power the DHT11 sensor and recover the data (temperature and humidity).
To do that, we have to wire the three pins of the DHT11 sensor: - Ground to the ground of the Arduino
- Vcc to the 5V
- Data to the pin 8 PWM
When the sensor is well powered, the red led should light up.

Then, wire the Arduino mega board the computer and upload the code.

![](<a href="https://www.hostingpics.net/viewer.php?id=657207Capturedcran20171203211040.png"><img src="https://img15.hostingpics.net/thumbs/mini_657207Capturedcran20171203211040.png" alt="Heberger image" /></a>)

# 5. Visualize the data
Once the code uploaded on the Arduino mega board, just start the monitor. You should have results like that:

<a target="_blank" href="http://www.hostingpics.net" title="Hebergeur d'image"><img src="https://img4.hostingpics.net/pics/791394Capturedcran20171114211252.png" border="0" alt="Hebergeur d'image" /></a>