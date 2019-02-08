# The sensors 
##  Connecting the sensor to the arduino board

To connect the sensor to the arduino board it's important to know the use of each pin. 

![](https://www.theengineeringprojects.com/wp-content/uploads/2018/06/introduction-to-arduino-mega-5.png)

### photo resistor sensor

We plug the voltage pin (red one) to 3,3V the ground pin (black one) to the ground and the SIG pin (yellow one) to A0. 

###  barometer sensor

The SCL pin (brown pin) is plugged to the SCL pin on the arduino (21) 
The SDA pin (white pin) is plugged to the SDA pin on the arduino (20) 
The voltage pin is plugged to the 3,3V on the arduino 
The ground pin is plugged to the ground on the arduino

###  Humidity and temperature sensor

The green Wire is plugged to the interupt zero on the diagram (PWM 2)
The red wire is for the voltage and plugged to the 3,3V on the arduino 
The black wire is for the ground and must be plug on the ground on the arduino


## Preparation of the environment

After that the sensors are plugged on the arduino board we have to link it with the computer. 
For that it is necessary to plug it to the sector for the alimentation and to the computer with a cable provided for this purpose.

Once the arduino development environment is installed and executed you have to make some adjustments. 
For that use COM3 and go on tools card type and choose the arduino mega 2560 card. 
Now you are ready to code. 

## Code arduino to collect the data 

In first you have to call the library for arduino sensors with this line of code:

`#include <ArduinoJson.h>`

`Then we initialize the variables: `

`String temperature;`

`String luminosity;`

`String pressure;`

`String sensor;`

`String id;`

`String data;`

`String dim;`

After that, we use this specific variable who is an array which is going to stock different values: temperature, humidity, luminosity, pressure.

`String userArray[] = {"temperature","humidity", "luminosity", "pressure"};`

In the following code we are going to use a counter, here the counter is define: it’s an integer initialized to 0.

`int i =0;`

The code of the temperature have to call first the library which correspond to the sensor of temperature&humidity : DHT.h.

`////////////////////DHT22`

`#include "DHT.h"`

We define what digital pin we're connected to.

`#define DHTPIN 2 `

Fort the communication we need to define which type of communication is used, here it’s DHT 22  (AM2302), AM2321

`#define DHTTYPE DHT22`

Now we return the value.

`DHT dht(DHTPIN, DHTTYPE);`

The photoresistor is using the Arduino analog pin A0

`////////////////////Photoresistor`

`const int pResistor = A0;`

The integer defines at the beginning take the value of the photoresistor

`int value;`

The code of the presure have to call first the library which correspond to the sensor of presure : Wire.h.

`////////////////////Pression`

`#include <Wire.h>`

Here the reasoning is an analogy than the Photoresistor code.

`#include <Adafruit_BMP085.h>`

`Adafruit_BMP085 bmp;`

The pressure code is using the void setup to recover the data.

`void setup() {`

The code call the port of the temperature and humidity sensor.

`////////////////////DHT22`

`Serial.begin(9600);`

Recover of the data

`dht.begin();`

The Set pResistor using the A0 pin as an input but it is optional

`////////////////////Photoresistor`

`pinMode(pResistor, INPUT);`

Initialization of a loop to recover the data of the pressure sensor.

`////////////////////Pression`

`if (!bmp.begin()) {`

If the sensor can’t find a data it return the following message : Could not find a valid BMP085 sensor, check wiring!

`Serial.println("Could not find a valid BMP085 sensor, check wiring!");`

The while loop is using to refresh the code once the data is return.

`while (1) {}`

`}`

`}`

Here we use a loop to put the value which is return in an array

`void loop() {`

`while(1){`

`sensor = userArray[i];`

we used a if condition to detect the temperature value

`////////////////////DHT22Temperature`

`if (sensor == "temperature"){`

when the condition is done a counter is increment.

`i = i + 1;`

Check if any reads failed and exit early (to try again).

`float t = dht.readTemperature();`

We use an if condition to return an error message if there is no data detect

`if (isnan(t)) {`

`Serial.println("Failed to read from DHT sensor!");`

`return;`

`}`

The temperature is the id 1 (define upper)

`id = 1;`

We print the id corresponding, here it’s 1 for temperature.

`Serial.print(id);`

`Serial.print(" ");`

The data of the temperature take the id 1 which is return on the screen with “t” corresponding to the text define at the beginning (temperature), the value extract from the sensor and the unity here “C”

`Serial.print(t);`

`Serial.println(" C");`

`data = t;`

`dim = "C";` 

`}`

Here the code is totally analog to the temperature sensor, check if any reads failed and exit early (to try again).

`////////////////////DHT22Humidity`

`if (sensor == "humidity"){`

`i = i + 1;`

`float h = dht.readHumidity();`

Analog : in case of a reading error a message is return

`if (isnan(h)) {`

`Serial.println("Failed to read from DHT sensor!");`

`return;`

`}`

Dim and data of humidity are given back.

`id = 2;`

`Serial.print(id);`

`Serial.print(" ");`

`Serial.print(h);`

`Serial.println(" %\t");`

`data = h;`

`dim = "%";`

`}`

The photoresistor used the same code than temperature. The data and the dimension are adapt.

`////////////////////Photoresistor`

`if (sensor == "luminosity"){`

`i = i + 1;`

`value = analogRead(pResistor);`

`id = 3;`

`Serial.print(id);`

`Serial.print(" ");`

`Serial.print(value);`

`Serial.println(" lux");`

`data = value;`

`dim = "lux";`

`}`

The presure used the same code than temperature. The data and the dimension are adapt.

`////////////////////Pression`

`if (sensor == "pressure"){`

`i = 0;`

`id = 4;`

`Serial.print(id);`

`Serial.print(" ");`

`Serial.print(bmp.readPressure());`

`data = bmp.readPressure();`

`Serial.println(" Pa");`

`dim = "Pa";`

`}`

Before to refresh a delay is used to be sure the is no trouble in the treatment of the different data.

`delay(10000);`

`}`

`}`

It is the end of the tutorial. If you want the code, it is available on the code part 
