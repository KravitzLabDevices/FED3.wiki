### The OEPS FED3 is not detected in the Arduino IDE and will not flash when I connect to the microUSB port on the PCB
There are three potential solutions to this:
1) The small switch must be in the "ON" position to flash the FED3.
2) You must use the microUSB port on the Adalogger M0 board to flash the OEPS FED3.  The microUSB port on the OEPS PCB is for charging only.  
3) The Adafruit Adalogger board needs to be in boot loader mode to accept code.  To do this, "double-click" (2 rapid pushes) the reset button.  The red LED on the board will start "breathing" indicating it is in boot loader more, see video of what the LED should look like [here](https://www.youtube.com/watch?v=-Ce02eltnIw). 

### The date and time on my FED3 are wrong
The date and time are set on the real time clock (RTC) chip and maintained with a CR1220 coin cell battery that should last about 5 years. If the battery has died or is not inserted correctly you may see a time of 165/165/2165 on the screen.  If this happens replace the CR1220 battery. If the battery is good but the time is set incorrectly, you will have to flash a [clock setting script](https://github.com/KravitzLabDevices/FED3/blob/master/ArduinoCode/FED3_OEPS_SetClock_021020.ino) to set the time. Flash this script and you should see the correct time and date appear on the screen of the FED3.  Then reflash the [latest FED3 code](https://github.com/KravitzLabDevices/FED3/tree/master/ArduinoCode).

### I see "Check SD Card!" on the display and the Neopixel strip illuminates in red
This indicates that you do not have a valid SD card inserted into FED3.  FED3 requires an SD card to operate (you can disable this requirement in the code but without a card it won't record any data!) If you are having trouble with a specific SD card you should try re-formatting it with the [formatting tool](https://www.sdcard.org/downloads/formatter/) developed by the SD association.

### I see "Check SD Card!" on the display and the Neopixel strip illuminates in red but I have a valid SD card inserted
You may be experiencing an issue with the Adafruit SAMD Boards package, which you install in the Boards Manager of the Arduino IDE. When Adafruit released version 1.5.6 something changed in how the Adalogger communicates with the SD card.  Versions including 1.5.5 and below work with the FED3 code, while versions including 1.5.6 and above do not (Adafruit is on verison 1.6 currently).  So far we haven't figured out why this is happening but you can work around it by downgrading your Adafruit SAMD Boards package to 1.5.5.  To do this, go to the boards manager, find the "Adafruit SAMD Boards" package and click on the "Select version" drop down menu.  Then choose 1.5.5 and install that.  You should then re-start the Arduino and re-flash the FED code. It is fine to run FED3 with the older Adafruit SAMD Boards package.
<br>

### FED3 is sluggish to start up, it takes a few seconds before anything happens
FED3 initializes the SD card during its startup routine and if the card contains a lot (>100) of datafiles this can cause delays at startup. It's not a problem but if you want to make the startup snappier try removing some of the files on the SD card.

<br>
***

## For other inquiries, please join the [Google group](https://groups.google.com/forum/#!forum/fedforum)

***
