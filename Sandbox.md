# Sandbox #
This page is used as a sandbox, primarily to test the layout of CAN messages.

---

### Ajar Status (Decklid, Door) ###
[...]

|Source      |Destination |
|:----------:|:----------:|
|SJB         |IPC        |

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
|ID |Byte 1|Byte 2|Byte 3|Byte 4|Byte 5|Byte 6|Byte 7|Byte 8|Description|
|:-:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----------|
|3B1|80    |00    |00    |00    |00    |00    |00    |00    |Driver side door open|
|3B1|48    |00    |00    |00    |00    |00    |00    |00    |Passenger side door and trunk open|
|3B1|C8    |00    |00    |00    |00    |00    |00    |00    |All open|
|3B1|00    |00    |00    |00    |00    |00    |00    |00    |All closed|

---

### Ambient Lighting Color ###

|Source      |Destination |
|:----------:|:----------:|
|IPC         |BCM-B       |

|CAN ID|Length |
|:----:|:-----:|
|3AC   |8 bytes|

##### Byte 1 ######
[...]  

##### Byte 2 ######
[...]  

##### Byte 3 ######
[...]  

##### Bytes 4-8 ######
[...]  

[...]  



|Bit 7|Bit 6|Bit 5|Bit 4|Bit 3|Bit 2|Bit 1|Bit 0|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|0|0|0|0|0|0|0|0|