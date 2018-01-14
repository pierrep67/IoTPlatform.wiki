* Resources on Sensors and distributed processing
* Tutorial

# 1. Material required
- Arduino mega board with cable 
- DHT22 temperature and humidity sensor
- MQ-2 gas sensor
- SEN0159 CO2 sensor
- LCD display with I2C 
- Clock module RTC
- Bi-color led (red/green)
- One bread board
- Ethernet shield
- Wires
- Computer

# 2. Software required
- Arduino software 
- DHT library
- LiquidCrystal_I2C library
- RTC library

Firstly, you have to downland the DHT and LiquidCrystal_I2C libraries. The LiquidCrystal library is straightforward available under Arduino: Croquis > Inclure une bibliothèque > Gérer les bibliothèques > LiquidCrystal_I2C. 

The DHT library is available on this internet link:
- https://github.com/adafruit/DHT-sensor-library

The RTC library is available on this internet link:
- http://www.rinkydinkelectronics.com/library.php?id=73

# 3. Programming
As a first step, include the DHT, LiquidCrystal_I2C and RTC libraries. Then, you will define the pin where the data from the DHT sensor will be transmit (pin 8 of the PWM). You also have to define the type of DHT sensor. Indeed, there are two types of DHT sensors: DHT11 and DHT12. In our case, it is a DHT22 sensor. You will after that parameter the size of the LCD display (16 x 2), the DHT sensor and the RTC module. Hence, define the RTC module DS3231. Then, you have to define two variables: R and G, which are both integer. These variables represent the two colors of the bi-color led. The variable R will be wire to the pin 9 of the PWM, and the variable G to the pin 10 of the PWM.

<a href="https://imgbb.com/"><img src="https://image.ibb.co/cNNPcR/Capture_d_cran_2018_01_14_13_02_43.png" alt="Capture_d_cran_2018_01_14_13_02_43" border="0"></a>

Then, in the void setup, we will start the DHT sensor and the lcd display. Hence, you have to define the two variables R and G as outputs. Set up the variable R at 0 and the variable G at 250. Indeed, at the beginning the bi-color led will be green and if the sensors detect some problems, the red color will switch on. We will see this part just after. Then, you have to configure the start point of the RTC module. That means that you have to set up  the starting time and starting date.

<a href="https://imgbb.com/"><img src="https://image.ibb.co/hoEqj6/Capture_d_cran_2018_01_14_13_02_55.png" alt="Capture_d_cran_2018_01_14_13_02_55" border="0"></a>

In the void loop, we will recover the data from the sensors. The variables h and t represent the humidity and the temperature recover from the DHT11 sensor. The variable smoke represents the presence of smoke in the room. This variable is an uncalibrated number. More the presence of smoke is important, more this number is high. Thus, both of these variables are integers. We will use three functions:
- dht.readHumidity(): recover the humidity in percentage
- dut.readTemperature(): recover the temperature in Celsius degrees
- analogRead(): recover the number that represents the presence of smoke and CO2

<a href="https://imgbb.com/"><img src="https://image.ibb.co/mw4CxR/Capture_d_cran_2018_01_14_13_03_36.png" alt="Capture_d_cran_2018_01_14_13_03_36" border="0"></a>

Then, we will print the result. On the LCD display, we will only print the humidity and the temperature. On the monitor, we will print the humidity, the temperature, the smoke and the date/time.

<a href="https://ibb.co/ijxt46"><img src="https://image.ibb.co/nE1aHR/Capture_d_cran_2018_01_14_13_03_56.png" alt="Capture_d_cran_2018_01_14_13_03_56" border="0"></a>

We will use these three variable in order to switch on the bi-color led in green or in red. First of all, we have to define some standards:
- the temperature must be comprised between 18°C and 22°C
- the presence of smoke must be inferior or equal than 360
- the presence of CO2 must superior or equal to 400

So, we will switch on green the bi-color led if the temperature is comprised between 18°C and 22°C, if the smoke is inferior or equal than 360 and if the CO2 is superior or equal than 400. In other cases, we will switch on red the bi-color led. To do that, we will use 2 if conditions. 
- In the first if condition, the temperature is comprised between 18°C and 22°C, the smoke is inferior or equal to 360 and the CO2 is superior or equal to 400. We will set up a 0 the variable R (red) and set up at 250 the variable G (green). After that, we will use the delay function, delay(1000): it will check every second the condition and change or not the color of the bi-color led. 
- In the second if condition, the temperature is or more or equal than 23 °C or less or equal than 17°C or the smoke is higher than 250. The presence of smoke is superior than 360 and the presence of CO2 is inferior than 400. In these cases, we will set up at 250 the variable R and set up at 0 the variable G. Hence, we will use the same delay function with the same parameters.

<a href="https://ibb.co/gzcRP6"><img src="https://preview.ibb.co/m7GxWm/Capture_d_cran_2018_01_14_13_04_44.png" alt="Capture_d_cran_2018_01_14_13_04_44" border="0"></a>

Then, just compile the code and check if there are any errors.

*The complete code is available into the "code" section.

# 4. Wires
We will now process to the wires:
- Arduino mega board: use two wires to power the bread board. One with the 5V, the other one with the ground
- DHT11 sensor: power the sensor with the 5V and ground of the bread board. The pin data will be connected to the pin 8 of the PWM
- Bi-color led: connect the pin red of the led to the pin 9 of the PWM and the pin green of the led to the pin 10 of the PWM. Then connect the ground to the ground of the bread board
- LCD display: we will use the I2C. Power the LCD display thanks to the bread board. After that, you have to connect the pins SDA (Serial Data Line) and SCL (Serial Clock Line) respectively to the pin SDA and SCL of the Arduino mega board
- MQ-2: Power the MQ-2 gas sensor thanks to the bread board. Then, connect the pin A0 of the sensor to the analog pin A0 of the Arduino mega board. The pin D0 of the sensor stays free
- SEN0159: Power the SEN0159 CO2 sensor thanks to the brad board. Hence, you have to connect the pin data of the sensor to the pin A1 of the Arduino mega board.

<a href="https://ibb.co/jhuCxR"><img src="https://preview.ibb.co/nAECxR/Capture_d_cran_2018_01_14_10_19_51.png" alt="Capture_d_cran_2018_01_14_10_19_51" border="0"></a><br /><a target='_blank' href='https://fr.imgbb.com/'></a><br />

# 5. Visualize the data
Once the code uploaded on the Arduino mega board, just start the monitor. You should have results like that:

<a href="https://ibb.co/d5nwrm"><img src="https://preview.ibb.co/fcNUBm/Capture_d_cran_2018_01_14_13_45_40.png" alt="Capture_d_cran_2018_01_14_13_45_40" border="0"></a><br /><a target='_blank' href='https://fr.imgbb.com/'>upload pictures</a><br />

Moreover, you should see on the LCD display, the temperature and the humidity.