With the SparkFun MP3 Player Shield [DEV-12660](https://www.sparkfun.com/sparkfun-mp3-player-shield.html) and the Music Instrument Shield [DEV-10587](https://www.sparkfun.com/sparkfun-music-instrument-shield.html) there is a risk of audio connections shorting to ground!

The VS1053B chip used on these boards provides a special DC reference voltage output: the chip generates the "GBUF" output, held at 1.25 VDC, to be tied to the sleeve of the headphone connection. When the player is quiet, the output and the reference are both 1.25 V, so no current flows. When signal is present, it's the potential difference between the output and GBUF that makes current flow, making the drivers in the headphones move, creating sound.

In spite of the "G" in it's name, GBUF is not ground 
- In the VS1053B pin descriptions (section 5 of the [datasheet](https://github.com/TheSaturdayThing/laser_seal_arduino/blob/master/docs/vs1053.pdf) ), it specifically warns us that pin 42 is the "Common buffer for headphones, do NOT connect to ground!". 
- This warning is repeated in section 3 of the chip [app note](https://github.com/TheSaturdayThing/laser_seal_arduino/blob/master/docs/vs10XXan_output.pdf) on the audio line-out connection.

### Why GBUF Floats

The VS1053's GBUF, LEFT, and RIGHT pins have a DC bias (offset) of approximately 1.25V (half the 2.5V analog supply V_AVDD) for two main reasons: 
- Headphone Amplifier Optimization: The chip is designed for portable, battery-powered applications to drive headphones. By biasing the output to a mid-supply voltage, the audio (AC) signal can swing both above and below this DC level within a single, positive power supply (2.5V), maximizing the available voltage swing (about 2V peak-to-peak) without requiring a negative power supply rail.
- Increased Loudness (Voltage Swing): This biasing scheme allows for greater loudness from headphones without the need for a higher supply voltage. The GBUF pin provides this common reference voltage. 

GBUF is NOT Ground: it is intended to be the common return path for a high-impedance headphone connection, eliminating the need for large DC-blocking capacitors for that specific use case.  If GBUF is connected directly to an external amplifier's ground or the main system ground, the chip's internal circuitry will try to drive that 1.2V to 0V. This causes a large current draw, which can trigger the chip's protection circuits (shutting down the audio drivers) or permanently damage the IC.
 
### Proper Connection Methods
- For Headphones: Connect the common pin (sleeve) of the headphone jack directly to the GBUF pin.
- For External Amplifiers/Line Out:
Do not connect GBUF to the external amplifier's ground or system ground.
You must use DC-blocking capacitors (e.g., 10µF electrolytic) on the LEFT and RIGHT audio output lines to the external amplifier's input, with a resistor (e.g., 10K) to ground on the amplifier side if needed, as per the application notes. This configuration works with the standard system ground (GND), not GBUF. 

See [schematic](https://github.com/TheSaturdayThing/laser_seal_arduino/blob/master/docs/MIDI%20Music%20Shield-v13.pdf)

See https://learn.sparkfun.com/tutorials/mp3-player-shield-hookup-guide-v15#getting-audio-out

A monophonic amplifier that is designed to work with floating input signal is the https://www.sparkfun.com/sparkfun-mono-audio-amp-breakout-tpa2005d1.html

An alternative MIDI/MP3 shield with stereo audio out that has proper audio filter caps and ground reference so it can be safely connected directly to headphones, a stereo system or other powered speakers: https://www.adafruit.com/product/1788

The differential input amplifier is also available separately: https://www.adafruit.com/product/1552