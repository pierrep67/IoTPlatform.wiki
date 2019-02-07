In this tutorial, we will connect an Arduino to a Raspberry Pi and have the Arduino send “Hello from Arduino” to the Raspberry Pi, and the Raspberry Pi will blink an LED upon receiving the command from the Arduino

![](https://zupimages.net/up/19/06/xsmb.jpg)

For communication, we will use simple serial communication over USB cable.

## Raspberry Pi part 

Connect the LED to pin number 11 as shown in the picture below.

![](https://zupimages.net/up/19/06/ascy.jpg)

Turn on the Raspberry Pi and open Python 3 in a new window.

Write the following code in the new window and save it. (Save to your desktop so you don't lose it.)

![](https://zupimages.net/up/19/06/09lx.png)

Now open Arduino IDE and upload the code from the tutorial 1.

![](https://zupimages.net/up/19/06/mgel.png)

Make sure the code is uploaded to Arduino.

In your Raspberry Pi interface, be sure to enable Serial and I2C in PiConfig.

![](https://zupimages.net/up/19/06/yq1k.jpg)

![](https://zupimages.net/up/19/06/x6bs.jpg)

Next, you'll need to restart your Raspberry Pi. Open the Terminal and execute these commands:

![](https://zupimages.net/up/19/06/bfoi.png)

Connect your Arduino to your Raspberry Pi.
Execute.

![](https://zupimages.net/up/19/06/o4zg.png)

Then find a line with /dev/ttyACM0 or something like /dev/ttyACM1 etc. (check for an ACM with any number 0,1,2 etc.)

![](https://zupimages.net/up/19/06/e0bf.png)

Open Python again and change ser=serial.Serial(“dev/ttyACM1”,9600) to the ACM number you found. So, if in your case you got ACM0, the line should look like this: ser=serial.Serial(“dev/ttyACM0”,9600)

Now run the program you just created in Python3. You will see  in the Python terminal the following screen, and your LED should be blinking as well!

![](https://zupimages.net/up/19/06/9zde.png)
