Microcontroller boards like the Arduino provide an I2C (Inter-Integrated Circuit) bus. This is a serial communication protocol used to connect it to other peripheral devices using only two wires, a serial data line (SDA) and a serial clock line (SCL), allowing a single master device to communicate with multiple slave devices using unique addresses. This two-wire system simplifies wiring and is commonly used for connecting components like sensors, displays, and real-time clocks. 

The I2C connection to peripherals requires 4 wires
- SDA
- SCL
- Voltage
- Ground

The voltage used depends on the requirements of the peripheral device (usually 5.0 or 3.3 volts).

On the Arduino Uno R3, the I2C SDA and SCL pins are open-drain with depopulated 5.1K pull-ups to +5 volts.  

[add more explanation of issues with SDA/SCL logic voltages]

# 3.3 volt Qwiic Board Addresses
| Device | HW Address | SW Set Address | I2C pull-ups |
|--------|------------|----------------|--------------|
| [Nav Switch](https://docs.sparkfun.com/SparkFun_Qwiic_Navigation_Switch) | 0x20 | -- | 2.2K |
| [Modulino Knob](https://docs.arduino.cc/hardware/modulino-knob) | 0x3A | 0x76 | None |
| [OLED Display](https://www.sparkfun.com/zio-qwiic-oled-display-1-5inch-128x128.html) | 0x3C | -- | 4.7K | 

# Wiring for 3.3v Qwiic expansion boards

<img src="https://m.media-amazon.com/images/I/71TV3AiTtXL._AC_SL1500_.jpg" alt="I2C" style="width:25%; height:auto;">

# 5.0 volt I2C Board Addresses
| Device | HW Address | SW Set Address | I2C pull-ups |
|--------|------------|----------------|--------------|
| [LCD 2004](http://wiki.sunfounder.cc/index.php?title=I2C_LCD2004) | 0x27 | -- | ?? |

# 5v I2C Display backpack

<img src="https://m.media-amazon.com/images/I/71MzP4CZQtL._AC_SL1500_.jpg" alt="Sunfounder" style="width:25%; height:auto;">

