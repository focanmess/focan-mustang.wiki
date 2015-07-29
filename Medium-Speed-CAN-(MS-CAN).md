# Medium Speed CAN (MS-CAN) #

* [Ajar Status \(Decklid, Door\)](#ajar-status-decklid-door)
* [Ambient Lighting Color](#ambient-lighting-color)
* [Ambient Lighting Status](#ambient-lighting-status)
* [Autolamp Delay, Autolock Commands](#autolamp-delay-autolock-commands)
* [Autolamp Delay, Autolock Status](#autolamp-delay-autolock-status)
* [Date and Time](#date-and-time)
* [English/Metric Display \(Navigation\)](#englishmetric-display-navigation)
* [English/Metric Mode](#englishmetric-mode)

---

### Ajar Status (Decklid, Door) ###
[...]  

|Source      |Destination |
|:----------:|:----------:|
|SJB         |IPC         |

|CAN ID|Length |
|:----:|:-----:|
|3B1   |8 bytes|

##### Byte 1 ######
If the doors and/or decklid are open, the corresponding bit is set.  

|Bit 7|Bit 6|Bit 5|Bit 4|Bit 3|Bit 2|Bit 1|Bit 0|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Driver Side Door|Passenger Side Door|0|0|Decklid|0|0|0|

##### Bytes 2-8 ######
Zero.  

##### Example Message(s) ######
|ID |B1 |B2 |B3 |B4 |B5 |B6 |B7 |B8 |Description|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:----------|
|3B1|80 |00 |00 |00 |00 |00 |00 |00 |Driver side door open|
|3B1|48 |00 |00 |00 |00 |00 |00 |00 |Passenger side door and trunk open|
|3B1|C8 |00 |00 |00 |00 |00 |00 |00 |All open|
|3B1|00 |00 |00 |00 |00 |00 |00 |00 |All closed|

---

### Ambient Lighting Color ###
The ambient lighting color is set on demand by the BCM.  

|Source      |Destination |
|:----------:|:----------:|
|IPC         |BCM-B       |

|CAN ID|Length |
|:----:|:-----:|
|3AC   |8 bytes|

##### Byte 1 ######
The first byte specifies whether or not ambient lighting is enabled, the dimming level, and the color.  

|Bit 7|Bit 6|Bit 5|Bit 4|Bit 3|Bit 2|Bit 1|Bit 0|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|0|Color Bit 2|Color Bit 1|Color Bit 0|0|T = MyColor|T = Low Dimming|1|

If bit 2 is true (1), MyColor is enabled. The custom color is defined in bytes 2 and 3 and the upper 4 bits of byte 1 (bits 3 to 7) are ignored. Otherwise, the standard colors are defined in bits 6, 5, and 4 as follows:  

|Color|Bit 6 (Color Bit 2)|Bit 5 (Color Bit 1)|Bit 4 (Color Bit 0)|Value|
|:---:|:---:|:---:|:---:|:---:|
|None (Off)|0|0|0|0|
|Ice Blue|0|0|1|1|
|White|0|1|0|2|
|Green|0|1|1|3|
|Purple|1|0|0|4|
|Blue|1|0|1|5|
|Orange|1|1|0|6|
|Red|1|1|1|7|

If bit 1 is true (1), the low dimming option is enabled. Otherwise, the high dimming option is enabled.  
Bit 0 appears to always be true.

##### Byte 2 ######
If bit 2 in byte 1 is true, byte 2 is used for specifying the red and green components of the custom color. Otherwise, byte 2 is 0.  

|Bit 7|Bit 6|Bit 5|Bit 4|Bit 3|Bit 2|Bit 1|Bit 0|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Red Bit 3|Red Bit 2|Red Bit 1|Red Bit 0|Green Bit 3|Green Bit 2|Green Bit 1|Green Bit 0|

The 4 bits of the color component can range in value from 1 (minimum) to 5 (maximum).  

##### Byte 3 ######
If bit 2 in byte 1 is true, byte 3 is used for specifying the blue component of the custom color. Otherwise, byte 3 is 0.  

|Bit 7|Bit 6|Bit 5|Bit 4|Bit 3|Bit 2|Bit 1|Bit 0|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Blue Bit 3|Blue Bit 2|Blue Bit 1|Blue Bit 0|0|0|0|0|

The 4 bits of the color component can range in value from 1 (minimum) to 5 (maximum).  

##### Bytes 4-8 ######
Zero.  

##### Example Message(s) ######
|ID |B1 |B2 |B3 |B4 |B5 |B6 |B7 |B8 |Description|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:----------|
|3AC|01 |00 |00 |00 |00 |00 |00 |00 |Ambient lighting turned off|
|3AC|31 |00 |00 |00 |00 |00 |00 |00 |Ambient lighting set to green (dimming high)|
|3AC|33 |00 |00 |00 |00 |00 |00 |00 |Ambient lighting set to green (dimming low)|
|3AC|15 |13 |50 |00 |00 |00 |00 |00 |Ambient lighting set to 1, 3, 5|
|3AC|15 |22 |20 |00 |00 |00 |00 |00 |Ambient lighting set to 2, 2, 2|

[Add message for ambient lighting status (3AD)]  

---

### Autolamp Delay, Autolock Commands ###
[...]  

|Source      |Destination |
|:----------:|:----------:|
|IPC         |SJB         |

|CAN ID|Length |
|:----:|:-----:|
|102   |8 bytes|

##### Byte 1 ######
Byte 1 configures the autolamp delay in seconds.  

|Delay (Seconds)|Value|
|:-------------:|:---:|
|Off            |0x00 |
|10             |0x0A |
|20             |0x14 |
|30             |0x1E |
|60             |0x3C |
|90             |0x5A |
|120            |0x78 |
|180            |0xB4 |
  
##### Byte 2 #####
Byte 2 configures autolock and autounlock.

|Bit 7|Bit 6|Bit 5|Bit 4|Bit 3|Bit 2|Bit 1|Bit 0|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|T = Autolock enabled|T = Autounlock enabled|0|0|0|0|0|0|

##### Bytes 3-8 ######
Zero.  

##### Example Message(s) ######
|ID |B1 |B2 |B3 |B4 |B5 |B6 |B7 |B8 |Description|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:----------|
|102|XX |XX |00 |00 |00 |00 |00 |00 |XX|
|102|XX |XX |00 |00 |00 |00 |00 |00 |XX|

---

### Autolamp Delay, Autolock Status ###
[...]  

---

### English/Metric Display (Navigation) ###
This message is transmitted once per second or on demand when changing the English/metric setting. Once the setting is changed, either by the ACM or the IPC, the setting is stored and transmitted in subsequent updates by the controller module (IPC?).  

|Source      |Destination |
|:----------:|:----------:|
|ACM         |IPC         |

|CAN ID|Length |
|:----:|:-----:|
|129   |8 bytes|

##### Byte 1 ######
Byte 1 is used to change the display units/mode. If the byte is 0x00, English units are displayed by the instrument panel cluster and the ACM. If the byte is 0x80, metric untis are display. For example, 0x00 will display the mileage in miles and the temperature in degrees Fahrenheit, while 0x00 will display the mileage in kilometers and the temperature in degrees Celsius.  

##### Bytes 2-8 ######
Zero.  

##### Example Message(s) ######
|ID |B1 |B2 |B3 |B4 |B5 |B6 |B7 |B8 |Description|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:----------|
|129|00 |00 |00 |00 |00 |00 |00 |00 |English units enabled|
|129|80 |00 |00 |00 |00 |00 |00 |00 |Metric units enabled|

---

### Date and Time###
[...]  

---

### English/Metric Mode ###
This message message appears to be equivalent to the English/Metric Display (Navigation) message, but rather transmitted from the IPC to the ACM and the HVAC modules to indicate the currently configured units (0x00 for English, 0x80 for metric).  

|Source      |Destination |
|:----------:|:----------:|
|IPC         |ACM, HVAC   |

|CAN ID|Length |
|:----:|:-----:|
|129   |8 bytes|

---

[...]