# This page will include FED3 extras, accessories, etc.

## FED3 nosepoke lights
Want multi-color controllable LEDs inside of the nosepokes?  Here is a simple mod to add them!  It costs ~$7 to get an individually controllable RGBW LED inside of each poke, and will require some SMD soldering but is a relatively simple mod.  You can purchase the PCB from Oshpark for ~$6 each in sets of 3:<br><br>
<a href="https://oshpark.com/shared_projects/JKrlNyqD"><img src="https://oshpark.com/packs/media/images/badge-5f4e3bf4bf68f72ff88bd92e0089e9cf.png" alt="Order from OSH Park"></img></a>

You will also need two Neopixel LEDs ($6 for a [10-pack from Adafruit](https://www.adafruit.com/product/2761))<br>
And two 10uF SMD capacitors (~6 cents each from [Digikey](https://www.digikey.pt/product-detail/pt/taiyo-yuden/TMK212BBJ106KG-T/587-2985-1-ND/2714178))<br>
Finally, to make it look nice inside the housing, I use 3mm clear plastic plugs I found on [Amazon](https://www.amazon.com/gp/product/B08DNMKZRN). <br> <br>
Instructional video for this mod:<br> [<img src="https://raw.githubusercontent.com/KravitzLabDevices/FED3/main/photos/PokeLightPhoto.png">](https://www.youtube.com/watch?v=2TXF03GLWG8)


***


## Short battery extension cable
The battery connection on FED3 is pretty annoying, as it is right next to the stepper and is difficult to plug in when swapping batteries.  As a workaround I looked for a small 2-pin LiPo extension cable but couldn't find one online.  So I designed a small PCB to fit this need.  Here is a link where you can purchase it from Oshpark, the PCB costs ~25 cents each.<p>
<a href="https://oshpark.com/shared_projects/pvPHkb7Y"><img src="https://oshpark.com/packs/media/images/badge-5f4e3bf4bf68f72ff88bd92e0089e9cf.png" alt="Order from OSH Park"></img></a>


You will also need a [JST PH 2.0 2-pin female connector with cable](https://www.adafruit.com/product/261), and a [male JST PH 2.0 2 pin through-hole connector](https://www.digikey.com/en/products/detail/jst-sales-america-inc/S2B-PH-K-S-LF-SN/926626). 
![Parts for JST PH 2.0 extension cable](https://raw.githubusercontent.com/KravitzLabDevices/FED3/main/photos/JST2.png)

Watch out when buying these parts from Amazon and make sure to read the reviews, apparently the polarity (red/black wire locations) can be reversed from some suppliers. Solder the JST female pigtail and male connector into the PCB and plug the cable into the Adalogger on the FED3. Now you have a battery extension that makes it much easier to swap out the battery!
![Assembled JST extension cable](https://github.com/KravitzLabDevices/FED3/blob/main/photos/JST3.png)
![Extension cable installed in FED3](https://raw.githubusercontent.com/KravitzLabDevices/FED3/main/photos/JST4.png)

