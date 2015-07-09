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
If the doors, decklid, and/or hood are open, the corresponding bit is set.  

|Bit 7|Bit 6|Bit 5|Bit 4|Bit 3|Bit 2|Bit 1|Bit 0|
|-----|-----|-----|-----|-----|-----|-----|-----|
|Driver Side Door|Passenger Side Door|X|X|Decklid|X|X|X|

##### Bytes 2-8 ######
Zero.  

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
|-----|-----|-----|-----|-----|-----|-----|-----|
|X|X|X|X|X|X|X|X|