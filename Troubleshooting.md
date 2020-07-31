### The OEPS FED3 is not detected in the Arduino IDE and will not flash when I connect to the microUSB port on the PCB
You must use the microUSB port on the Adalogger M0 board to flash the OEPS FED3.  The microUSB port on the OEPS PCB is for charging only.  
<br>
### I see "Check SD Card!" on the display and the Neopixel strip illuminates in red
This indicates that you do not have a valid SD card inserted into FED3.  FED3 requires an SD card to operate (you can disable this requirement in the code but without a card it won't record any data!)

### I see "Check SD Card!" on the display and the Neopixel strip illuminates in red but I have a valid SD card inserted
You may be experiencing an issue with the Adafruit SAMD Boards package, which you install in the Boards Manager of the Arduino IDE. When Adafruit released version 1.5.6 something changed in how the Adalogger communicates with the SD card.  Versions including 1.5.5 and below work with the FED3 code, while versions including 1.5.6 and above do not (Adafruit is on verison 1.6 currently).  So far we haven't figured out why this is happening but you can work around it by downgrading your Adafruit SAMD Boards package to 1.5.5.  To do this, go to the boards manager, find the "Adafruit SAMD Boards" package and click on the "Select version" drop down menu.  Then choose 1.5.5 and install that.  You should then re-start the Arduino and re-flash the FED code. It is fine to run FED3 with the older Adafruit SAMD Boards package.
<br>

***

## For other inquiries, please join the [Google group](https://groups.google.com/forum/#!forum/fedforum)

***
