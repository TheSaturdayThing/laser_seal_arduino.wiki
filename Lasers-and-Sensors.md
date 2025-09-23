There are 17 laser and sensor pairs arranged around the circumference of the seal.

<img width="721" height="719" alt="MIT_Seal" src="https://github.com/user-attachments/assets/16418cfe-bfd0-4990-90cb-0766e3592b92" />


### Laser Circuit

Each [laser](https://www.adafruit.com/product/1054) is a self-contained module powered by 5V DC.

![](https://cdn-shop.adafruit.com/970x728/1054-04.jpg)

### Sensor Circuit

![](https://i.sstatic.net/loLMx.png)

* When the photocell is illuminated by the laser, its resistance (R1) is low and has less of a voltage drop, so VOUT is high.
* When the photocell is in shadow, its resistance increases and so does the voltage drop, so VOUT decreases.
* Arduino digital inputs can have their internal pull-up resistor enabled
* Since each photocell can have a range of R1 resistance values, a different R2 resistor needed to be chosen for each sensor so that
  * Illuminated cell's  VOUT was 3 to 5 volts, read as a logic high by the Arduino digital input 
  * Shadowed cell's VOUT was 0 to 1.5 volts, read as a logic low by the Arduino digital input



