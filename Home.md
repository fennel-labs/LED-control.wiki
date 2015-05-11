# Welcome to LED Control Wiki
## About this project
This project was developed after I had to find out that controlling my RGB ambient light with the normal infrared remote control was complicated and not reliable. Within approximately 5 months I was able to control my LEDs with a Bluetooth-enabled Android Device running a self programmed app. On the hardware side an Arduino is receiving the commands and controlling three PWM signals.

The app is available at Google Play for free (but closed source), the Arduino sketch is released under Apache License.

## Requirements
You need a few things to get started:
* Arduino Uno
* Android powered Phone/Tablet with bluetooth running Android 4.0 or above
* RGB-LED-Stripes with common anode (one common '+' and a seperate '-/GND' for each color) (you can also use stripes with **common cathodes**, but the showed circuit diagramm **will not work**)
* External Power Supply (to power arduino and LEDs)
* USART capable bluetooth module (for example HC-06, available on ebay for < 10$)
* 3x 220 Ohm resistor (470 will also work)
* 3x N-Channel Power-MOSFETs (enhancement mode) (for example IRF1404)

optional
* 1x 4,7 kOhm resistor
* 1x 10 kOhm resistor

## Building the Hardware
Connect the arduino and the others parts as showed below. Be sure that you do not change the RX pin with the TX pin of the bluetooth module. In General: RX of the bluetooth module has to be connected to TX of arduino and vice versa.

**Caution:** The HC-06 bluetooth module I bought works with 3,3V. You can power it with 5V because there is a built-in voltage regulator, but **RX and TX are not 5V tolerant**. To avoid permanent damage the arduino voltage is reduced to 3,3V by a voltage divider (therefore the 4k7 and 10k resistors). On the other hand a special step-up circuit is not necessary because the arduino recognizes 3,3V as HIGH-Level 

**Note:** For permanent installations you should solder circuit on a Arduino Proto Shield (bought or home made). I personally soldered everything on a stripboard and put the whole thing in a small case. 

**Note:** You don't need the connection to TX of the bluetooth module, because nothing will be send back to the android device. Just remove the connection from pin 3 (arduino) to TX (bluetooth module) and the voltage divider. It may be possible that a bidirectional communication will be used in future releases.
