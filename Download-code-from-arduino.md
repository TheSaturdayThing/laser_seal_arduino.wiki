https://forum.arduino.cc/t/downloading-existing-code/872624/12


   avrdude -c arduino -p atmega328p -P COM3 -b 115200 -D -U flash:r:read_code.hex:i


First, we’re going to do a dummy upload in the Arduino IDE in order to get it to help us generate the avrdude command used to read the program from the Arduino board:

Plug your Arduino board that contains the program you want to read into your computer.
Select your board from the Arduino IDE’s Tools > Board menu.
Select your board’s port from the Tools > Port menu.
VERY IMPORTANT: Unplug your board from your computer.
File > Preferences
Check the box next to "Show verbose output during > upload".
Click the OK button.
Sketch > Upload
Wait for the upload to fail.
Scroll up the black console window at the bottom of the Arduino IDE window until you see the avrdude command that was generated for the upload. It will look something like this:
E:\Arduino\hardware\tools\avr\avrdude -CE:\Arduino\hardware\tools\avr/etc/avrdude.conf -v -patmega328p -carduino -PCOM17 -b115200 -D -Uflash:w:C:\Users\per\AppData\Local\Temp\arduino_build_91864/sketch_jan22b.ino.hex:i
Select the full text of the upload command.
Press Ctrl+C. This will copy the upload command to the clipboard.
Next, you need to modify the upload command to read the hex file out of your Arduino board:
Start a text editor program.
In the text editor window, press Ctrl+V. This will paste the command into the text editor.
The end of the command will look something like this:
-D -Uflash:w:C:\Users\per\AppData\Local\Temp\arduino_build_91864/sketch_jan22b.ino.hex:i
That is the part of the command that tells it to write.
Replace that part of the command with the command that tells AVRDUDE to read:
-Uflash:r:readfile.hex:i
That will cause the read file to be named "readfile.hex", which will be saved to whichever folder you run the command from. So now the full command looks something like this:
E:\Arduino\hardware\tools\avr\avrdude -CE:\Arduino\hardware\tools\avr/etc/avrdude.conf -v -patmega328p -carduino -PCOM17 -b115200 -D -Uflash:r:readfile.hex:i
If the paths in the command contain spaces, wrap the paths in quotes.
Plug your Arduino board into your computer.
Copy and paste the command from the text editor to the command line
If you are using to an ATmega32U4-based board (e.g., Leonardo, Micro, Yun), you’ll need to press and release the reset button on the board immediately after running the command. If you are using a Pro Micro, use a wire to momentarily connect the RST and GND pins. If you are using a Yun, press and release the "32U4 RST" button quickly twice. Wait about a second after resetting the board before running the command.
Run the command.
Wait for the command to finish successfully.
Writing the file to a board

You can follow a similar procedure to write the file to another Arduino board. Remember that this file was compiled specifically for the Arduino board you read it from. You can’t use it with an Arduino board that has a different configuration. For example, if you read it from an Uno, it is compiled for an ATmega328P running at 16 MHz, and won't work correctly on a board with a different microcontroller or clock speed.

Generate model command

First, we’re going to do a dummy upload in the Arduino IDE in order to get it to help us generate the avrdude command used to write the program to the Arduino board.

Note: It doesn't matter whether the upload will succeed or fail. You get the command either way.

Plug the Arduino board you want to write to into your computer.
Select your board from the Arduino IDE’s Tools > Board menu.
Select your board’s port from the Tools > Port menu.
Select File > Preferences from the Arduino IDE's menus.
Check the box next to "Show verbose output during: [] upload".
Click the OK button.
Select Sketch > Upload from the Arduino IDE's menus.
Wait for the upload to finish/fail.
Scroll up the black console window at the bottom of the Arduino IDE window until you see the avrdude command that was generated for the upload. It will look something like this:
E:\Arduino\hardware\tools\avr\avrdude -CE:\Arduino\hardware\tools\avr/etc/avrdude.conf -v -patmega328p -carduino -PCOM17 -b115200 -D -Uflash:w:C:\Users\per\AppData\Local\Temp\arduino_build_91864/sketch_jan22b.ino.hex:i
Select the full text of the upload command.
Press Ctrl+C. This will [copy](https://lifehacker.com/how-to-copy-cut-and-paste-for-beginners-5801525) the upload command to the clipboard.
Customize command

Next, you need to modify the upload command to write the hex file you read from your other Arduino board:

Start a text editor program.
In the text editor window, press Ctrl+V. This will [paste](https://lifehacker.com/how-to-copy-cut-and-paste-for-beginners-5801525) the command into the text editor. The end of the command will look something like this:
-D -Uflash:w:C:\Users\per\AppData\Local\Temp\arduino_build_91864/sketch_jan22b.ino.hex:i
That is the part of the command that tells it to write.
Replace the filename in that part of the command with the name of the file you read:
-Uflash:w:readfile.hex:i
So now the full command looks something like this:
E:\Arduino\hardware\tools\avr\avrdude -CE:\Arduino\hardware\tools\avr/etc/avrdude.conf -v -patmega328p -carduino -PCOM17 -b115200 -D -Uflash:w:readfile.hex:i
If the paths in the command contain spaces, wrap the paths in quotes.
Run command

Now the write command is all prepared. It's time to run it!

Plug the Arduino board you want to write to into your computer.
Select the full text of the write command in your text editor.
Press Ctrl+C. This will [copy](https://lifehacker.com/how-to-copy-cut-and-paste-for-beginners-5801525) the write command to the clipboard.
Open a command line terminal. On Windows, you can use the [Run dialog](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/hh831491(v=ws.11)#open-the-run-dialog-box), [PowerShell](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/hh831491(v=ws.11)#start-windows-powershell), or [cmd](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/hh831491(v=ws.11)#open-command-prompt).
In the command line, press Ctrl+V. This will [paste](https://lifehacker.com/how-to-copy-cut-and-paste-for-beginners-5801525) the avrdude command.
If you are uploading to an ATmega32U4-based board (e.g., [Leonardo](https://store.arduino.cc/arduino-leonardo-with-headers), [Arduino Micro](https://store.arduino.cc/arduino-micro)), you’ll need to press and release the reset button on the board before running the command. If you are using a [Pro Micro](https://www.sparkfun.com/products/12640), use a wire to momentarily connect the RST and GND pins. If you are using a [Yun](https://store.arduino.cc/arduino-yun-rev-2), press and release the "32U4 RST" button quickly twice. Wait about one second before running the command.
Press Enter to run the command.
Wait for the writing process to finish successfully.