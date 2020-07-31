### The OEPS FED3 is not detected in the Arduino IDE and will not flash when I connect to the microUSB port on the PCB
You must use the microUSB port on the Adalogger M0 board to flash the OEPS FED3.  The microUSB port on the OEPS PCB is for charging only.  
<br>
### I see "Check SD Card!" on the display and the Neopixel strip illuminating in red
The issue is the Adafruit SAMD Boards package, which you install in the Boards Manager - when Adafruit released version 1.5.6 something changed in how the Adalogger communicates with the SD card.  Versions including 1.5.5 and below work with the FED3 code, while versions including 1.5.6 and above do not (Adafruit is on verison 1.6 currently).  So far we haven't figured out why this is happening but you can work around it by downgrading your Adafruit SAMD Boards package to 1.5.5.  To do this, go to the boards manager, find the "Adafruit SAMD Boards" package and click on the "Select version" drop down menu.  Then choose 1.5.5 and install that.  You should then re-start the Arduino and re-flash the FED code. 
<br>

***

## For other inquiries, please join the [Google group](https://groups.google.com/forum/#!forum/fedforum)

***
