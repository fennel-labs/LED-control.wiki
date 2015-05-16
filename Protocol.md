## Introduction
The used protocol for transmitting data from Android to Arduino is very simple: The bluetooth connection is in SPP-mode (_Serial Port Profile_). Each datagram consists of 6 bytes and represents a complete and independent command. If an error occurs during receiving (byte lost) the receiver will wait until a new delimiter byte is detected. Since the delimiter char is ambigous, this procedure can be repeated until a valid datagramm will be received.

## Datagram structure
Each datagram has the following structure. Currently, only one way communication is implemented.

* Byte 0: address of the LED (for future use, currently always _0x00_, but is not checked by Arduino)
* Byte 1: LED mode
     * _0x00_ monochrome mode
     * _0x01_ fading mode
* Byte 2-4: options
* Byte 5: delimiter byte _';'_

In monochrome mode byte 2-4 have to following content:
* Byte 2: red value (unsigned char)
* Byte 3: green value (unsigned char)
* Byte 4: blue value (unsigned char)

In fading mode byte 2-4 have the following content:
* Byte 2: speed from 0 (low speed) to 255 (high speed)
* Byte 3: animation turned on (_0x00_) or turned off (_0x01_)
* Byte 4: unused
