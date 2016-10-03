On this site I want to show you how to set up ArduBoardControl.

#Bill of material

What do I need to set up the ArduBoardControl?

##TX (Sending site / Remote)
* Arduino Nano 328P
* nRF24L01
* LED WS2811 4x
* A device like the Nunchuk with
  * 2 Potis to use as a joystick
  * 2 buttons
  * a case
* some wires
* patience

##RX (Receiver site)
* Arduino Nano 328P
* nRF24L01
* 6 pin JST plug

#Preparation
##Arduino IDE
You need to install the [Arduino IDE](https://www.arduino.cc/en/Main/Software) to compile and upload the firmware to the Arduino.
##Libraries
You also need to install the following libraries: 

* [VescUartControl](https://github.com/RollingGecko/VescUartControl/archive/master.zip)
* [nRF24L01 library](https://github.com/TMRh20/RF24/archive/master.zip)
* [Adaruit NeoPixel Library](https://travis-ci.org/adafruit/Adafruit_NeoPixel.svg?branch=master)](https://travis-ci.org/adafruit/Adafruit_NeoPixel)

Download the libraries and copy them to your related library folder: (e.g. \..\Arduino\libraries)

#Pin settings
##For RX
You will find the pin settings in the RX [Config.h](https://github.com/RollingGecko/ArduBoardControler/blob/master/ArduBoardControler_Rx/Config.h) file.
##For TX
You will find the pin settings in the TX [Config.h](https://github.com/RollingGecko/ArduBoardControler/blob/master/ArduBoardControler_TX/Config.h) file.
#Setup the VESC
The VESC already includes all relevant changes needed to run ArduBoardControler with FW 2.10 or higher. Just configure with the BLDC-tool: 

    App Configuration > General > App to use UART

Nunchuk app will then be automatically used. 

Fine adjustment to the Nunchuck-app can be done in 

    App Configuration > Nunchuk.

#Hints
##nRF24L01
Please check also this page with usefull tips: http://arduino-info.wikispaces.com/Nrf24L01-2.4GHz-HowTo

Most important is to add a 10 µF Capacitor (Tantal) between GND and 3,3V because the voltage regulator on the Arduino nano is a bit weak.

##OLED
The OLED was a subject that caused me a lot of problems. I bought a couple of them from ebay till I found one that I was able to work with.
I was successfully with an SPI OLED like this: 
![](https://github.com/RollingGecko/ArduBoardControler/blob/gh-pages/images/Pictures/OLED.jpg)
It is a .96' with 128x64 pixels and a SSD1306 chipset.
Please check out a bit by yourself around the U8glib and the supported displays [Supported devices](https://github.com/RollingGecko/ArduBoardControler/blob/gh-pages/images/Pictures/OLED.jpg)
And feel free to share your experience with us.
