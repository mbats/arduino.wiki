This tutorial describes how to setup the Arduino Designer.

#  Install the Arduino IDE

First step is to [download and install the Arduino IDE](http://arduino.cc/en/Main/Software#.UwHPp44cYyQ).
Download the zip according to your operating system.

_Pay attention in order that Arduino Designer works on Windows please install the [older version 1.0.5](http://arduino.cc/en/Main/OldSoftwareReleases) of the Arduino IDE._

Then extract the zip file in order that there is _**no space**_ in the path (C:\Arduino or /home/melanie/Arduino).

And launch the `arduino` executable :
![Arduino IDE Executable](https://github.com/mbats/arduino/blob/master/documents/images/Arduino_IDE_Launcher.png?raw=true)

If the Arduino IDE is well installed, you will see :

![Arduino IDE](https://github.com/mbats/arduino/blob/master/documents/images/Arduino_IDE.png?raw=true)

Close the Arduino IDE.

# Install the Arduino Designer

Next step is to download the [Arduino Designer](https://github.com/mbats/arduino/wiki/Download).

Extract the zip. Pay attention that there is _**no space**_ in the path (C:\ArduinoDesigner or /home/melanie/ArduinoDesigner).
And run the `arduinodesigner` executable to start it.
![Arduino Designer Executable](https://github.com/mbats/arduino/blob/master/documents/images/ArduinoDesigner_Launcher.png?raw=true)

The UI of the Arduino Designer defines no menu, just one toolbar with 4 different buttons to : manage the project, define the hardware modules used and to define the software that would be uploaded on the hardware platform.

In Arduino Designer, you will have to set the path of the Arduino IDE.

Go to the `Preferences` : 

![Preferences](https://github.com/mbats/arduino/blob/master/documents/images/Preferences_Menu.png?raw=true)

Set the path to the Arduino IDE folder which contains the `arduino` executable:
![Preferences dialog](https://github.com/mbats/arduino/blob/master/documents/images/Preferences_Dialog.png?raw=true)

And define also the Arduino serial port. Common values are:
* Windows: `COM3`
* Linux: `/dev/ttyACM0` or `/dev/ttyACM1`
* Mac: `/dev/tty.usbmodem621`

See also the [Arduino FAQ](http://arduino.cc/en/guide/troubleshooting#toc1) for more details on how to find which serial port should be used.