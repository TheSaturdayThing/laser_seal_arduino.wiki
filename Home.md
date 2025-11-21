Welcome to the laser_seal_arduino wiki!

# HELP!!!

There is currently no code or schematics for the MIT Laser Seal in 4-409

TO DO:
* ~~Save the MP3 files from the MIDI shield SD card~~- Done
* ~~Reverse engineer what the Arduino code does~~- Too hard, but got code from Oliver & Daniel
  * Extract dump: https://forum.arduino.cc/t/reverse-engineer-dump/1241930/4
  * Decompile with Ghidra: https://github.com/NationalSecurityAgency/ghidra
* ~~What are the two ribbon cables connected to~~- (a) Sensors to Arduino Mega Header (b) Acrylic LED lighting to Arduino?
* ~~Where does the single black wire go~~- Sensor ground bus to Arduino Mega Ground?
* ~~Where does the single white wire go~~- 17th sensor, #00
* What orientation when plugging sensor cable into Mega header?
* Does pitch increase or decrease as lasers are sequentially blocked?- Does blocking S00 have a lower pitch than blocking S16?
* ~~Where do the two wires with double pins connect to~~- Power and Ground from Arduino to sensors
* Why are lasers and sensors on separate power and ground busses?
* Replace/re-glue broken plywood parts - see CAD files to cut replacement parts
* Redo broken or impractical wiring- wires pull out of Arduino, power is intermittent
* Align acrylic with lasers
* Align lasers with photosensors
* Build laser pointer for testing
* Measure low and high voltages from photosensors
* Labels and schematics
* How is acrylic edge lighting powered and controlled?
* [OLD v4-1-11](https://learn.sparkfun.com/tutorials/mp3-player-shield-hookup) version of MP3 Shield
* [NEW v15](https://learn.sparkfun.com/tutorials/mp3-player-shield-hookup-guide-v15) version of MP3 Shield

