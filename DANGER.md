With the SparkFun MP3 Player Shield [DEV-12660](https://www.sparkfun.com/sparkfun-mp3-player-shield.html) and the Music Instrument Shield [DEV-10587](https://www.sparkfun.com/sparkfun-music-instrument-shield.html) there is a risk of audio connections shorting to ground!

The VS1053B chip provides a special DC reference voltage output. The chip generates the "GBUF" output, held at 1.25 VDC, to be tied to the sleeve of the headphone connection. When the player is quiet, the output and the reference are both 1.25 V, so no current flows. When signal is present, it's the potential difference between the output and GBUF that makes current flow, making the drivers in the headphones move, creating sound.

In spite of the "G" in it's name, GBUF is not ground - in the pin descriptions, section 5 of the [datasheet](https://github.com/TheSaturdayThing/laser_seal_arduino/blob/master/docs/vs1053.pdf) specifically warns us that pin 42 is the "Common buffer for headphones, do NOT connect to ground!". This is repeated in section 3 of the [app note](https://github.com/TheSaturdayThing/laser_seal_arduino/blob/master/docs/vs10XXan_output.pdf) on the audio line-out connection.

See [schematic](https://github.com/TheSaturdayThing/laser_seal_arduino/blob/master/docs/MIDI%20Music%20Shield-v13.pdf)

See https://learn.sparkfun.com/tutorials/mp3-player-shield-hookup-guide-v15#getting-audio-out


