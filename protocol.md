## Introduction
The used protocol for transmitting data from Android to Arduino is very simple: The bluetooth connection is in SPP-mode (_Serial Port Profile_). Each datagram consists of 6 bytes and represents a complete and independent command. If an error occurs during receiving (byte lost) the receiver will wait until a new delimiter char is detected. Since the delimiter char is ambigous, this procedure can be repeated until a valid datagramm will be received.

## The datagram
Each datagram is built withe the following structure. Currently, only one way communication is implemented.

* Byte 0: address of the LED (at the moment only for future use, will be always 0x00, but is not checked by Arduino)
* Byte 1: LED mode
     * 0x00 monochrome mode
     * 0x01 fading mode
* Byte 2-4: options
* Byte 5: delimiter byte ';'

In monochrome mode byte 2-4 have to following content:
* Byte 2: red value
* Byte 3: green value
* Byte 4: blue value

In fading mode, byte 2-4 have the following content:
* Byte 2: speed from 0 (low speed) to 255 (high speed)
* Byte 3: animation turned on (0x00) or turned off (0x01)
* Byte 4: unused

