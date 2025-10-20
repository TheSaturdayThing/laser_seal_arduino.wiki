### Power
* Separate power rails
  * Lasers
  * Sensors
  * Edge lighting
  * Arduino/MIDI
  * Speakers
* Separate control of power for on/off/standby
* Power Arduino from regulated +5V input to free up USB port for programming and serial console
  * USB: 5V @ 0.5 amps
  * Barrel jack: 6V-12V @1 amps
  * Greater range for Uno [R4](https://docs.arduino.cc/tutorials/uno-r4-minima/cheat-sheet/) vs [R3](https://docs.arduino.cc/learn/electronics/power-pins/)

### Sensors
* Use analog inputs instead of digital to read sensors
  * On/off threshold for each photosensor can be set in software instead of using resistors to set digital voltage levels
  * Simplifies wiring of sensors
  * Analog muxes can allow expansion beyond Arduino limit of 6 input pins (A0-A5)
* MEMS control to align laser and sensor
* Automatic scan of sensor voltage levels to set thresholds (at each power-on or store settings in non-volatile memory)
* Use steered laser source instead of discrete emitters
  * Would this work with smoke as trigger source?
* Use camera for object detection to play notes
  * Still have lasers for appearance
  * Sensors could be passive targets (ambient lit) or active emitters (visible LED or IR for dark conditions)

### Logic
* Is Arduino still the right choice for logic?
* Expose USB port for programming and debug
* Add digital display and buttons for interactive control
  * Test mode
  * Programming mode
  * Lighting effects/features
  * Sound selection (different MIDI libraries; animal noises)
* Use I2C/SPI cables to allow distribution of devices within chassis
* Store settings in Arduino EEPROM (EEPROM is limited in size (1024 bytes on an Uno) and write endurance (around 100,000 write cycles))