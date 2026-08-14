Sensor wiring consists of
- A single white wire running from a sensor to an Arduino digital input at header pin 38
- A 16 conductor ribbon cable (red wire indicates position #1) connected to the remaining 16 sensors
- A single black wire to provide the Arduino with a ground reference
- Voltages are measured at the end of the cable with the photocell either lit up or shadowed

|Wire Number|Sensor Number|Header Pin|R2 OHMS|VOUT LIT|VOUT SHADOW|
|:---------:|:-----------:|:--------:|:-----:|:------:|:---------:|
| White | 00 | 38 | (ohms) | 0 | 0 |
| 1 | 1 |  |
| 2 | 2 |  |
| 3 | 3 |  |
| 4 | 4 |  |
| 5 | 5 |  |
| 6 | 6 |  |
| 7 | 7 |  |
| 8 | 8 |  |
| 9 | 9 |  |
| 10 | 10 |  |
| 11 | 11 |  |
| 12 | 12 |  |
| 13 | 13 |  |
| 14 | 14 |  |
| 15 | 15 |  |
| 16 | 16 |  |
| Black | x | GND | x | x | x |

### Arduino Mega 2560 Pinout
Sensors: single white wire on D38; 16 conductor ribbon cable on D22 thru D37 (red mark at top)  
Edge LEDs: 16 conductor ribbon cable on D40 thru GND

| = | = | = |
| :--: | :--: | :--: | 
| ------ 5.5 x 2.1mm Jack (7-12VDC @ 1.0A) | ------ | USB-B (Data, 5VDC @ 0.5A) |
| 20mA per pin | <img width="701" height="1358" alt="image" src="https://github.com/user-attachments/assets/77d4d421-6854-4829-af2f-5ebe0bd06786" /> | 20mA per pin  |
