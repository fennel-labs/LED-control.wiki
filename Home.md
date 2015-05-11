# Welcome to LED Control Wiki
## About this project
This project was developed after I had to find out that controlling my RGB ambient light with the normal infrared remote control was complicated and not reliable. Within approximately 5 months of work, I was able to control my LEDs with a Bluetooth-enabled Android Device running a self programmed app. On the hardware side an Arduino is receiving the commands and controlling three PWM signals.

The app is available at Google Play for free (but closed source), the Arduino sketch is released under Apache Licencse.

## Requirements
You need a few things to get started:
* Arduino Uno
* Android powered Phone/Tablet with bluetooth running Android 4.0 or above
* RGB-LED-Stripes with common anode (one common '+' and a seperate '-/GND' for each color)
* External Power Supply (to power arduino and LEDs)
* USART capable bluetooth module (for example HC-06, available on ebay for < 10$)
* 3x 220 Ohm resistor
* 3x N-Channel Power-MOSFETs (enhancement mode) (for example IRF1404)

optional
* 1x 4,7 kOhm resistor
* 1x 10 kOhm resistor
