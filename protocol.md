## Introduction
The used protocol for transmitting data from Android to Arduino is very simple: The bluetooth connection is in SPP-mode (_Serial Port Profile_). Each datagram consists of 6 bytes and represents a complete and independent command.

## The datagram
Each datagram is built withe the following structure. Currently, there is only one way communication.

* Byte 0: address of the LED (at the moment only for future use, will be always 0x00, but is not checked by Arduino)
* Byte 1: the mode
