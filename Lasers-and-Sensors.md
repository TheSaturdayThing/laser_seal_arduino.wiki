There are 17 laser and sensor pairs arranged around the circumference of the seal.  
(Labeled '00' to '16')

<img width="721" height="719" alt="MIT_Seal" src="https://github.com/user-attachments/assets/3c3b7df6-3c12-453e-a73e-bda23b50d705" />

### Laser Circuit

Each [laser](https://www.adafruit.com/product/1054) is a self-contained module powered by 5V DC.

![](https://cdn-shop.adafruit.com/970x728/1054-04.jpg)

### Sensor Circuit
* Each sensor consist of a CdS photocell and a resistor forming a voltage divider from +5V to GND

![](https://i.sstatic.net/loLMx.png)

* When the photocell is illuminated by the laser, its resistance (R1) is low and has less of a voltage drop, so VOUT is high.
* When the photocell is in shadow, its resistance increases and so does the voltage drop, so VOUT decreases.
* Arduino digital inputs should have their internal pull-up resistors enabled to avoid floating signals
* Since each photocell can have a range of R1 resistance value, a different R2 resistor needs to be chosen for each sensor so that
  * An illuminated sensor's VOUT is 3 to 5 volts, read as a logic 1 by the Arduino digital input 
  * A shadowed sensor's VOUT is 0 to 1.5 volts, read as a logic 0 by the Arduino digital input



