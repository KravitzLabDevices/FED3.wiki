# This page will include FED3 extras, accessories, etc.

## Cage wall dividers
In June of 2019 Zane Andrews and Nino Benci from Monash University posted a cool idea to the FED3 forum.  They used a simple laser-cut piece of acrylic in the cage to block the mice from climbing on the top of FED3, keeping the FED3 cleaner.  Here is a photo of their design. ![design](https://cdn.hackaday.io/images/3256841585495339870.711495f3a518fce5c670a49a8f203b5f)

This idea was also designed to fit in our cages (AllenTown NexGen caging), with editable 3D print files available [here](https://www.tinkercad.com/things/3iAJLrCIp1a) (you can edit them to fit your own caging). These include small cut-outs for 3x8mm round magnets (the same ones on the front-plate of FED3) to hold it in place. Photo of wall in a cage with a FED3:
![](https://cdn.hackaday.io/images/9514631585495640448.29c7ecc85191f270cfac24e988a322c0)

## Short battery extension cable
The battery connection on FED3 is pretty annoying, as it is right next to the stepper and is difficult to plug in when swapping batteries.  As a workaround I looked for a small 2-pin LiPo extension cable but couldn't find one online.  So I designed a small PCB to fit this need.  Here is a link where you can purchase it from Oshpark, the PCB costs ~25 cents each.<p>
<a href="https://oshpark.com/shared_projects/pvPHkb7Y"><img src="https://oshpark.com/packs/media/images/badge-5f4e3bf4bf68f72ff88bd92e0089e9cf.png" alt="Order from OSH Park"></img></a>


You will also need a [JST PH 2.0 2-pin female connector with cable](https://www.adafruit.com/product/261), and a [male JST PH 2.0 2 pin through-hole connector](https://www.digikey.com/en/products/detail/jst-sales-america-inc/S2B-PH-K-S-LF-SN/926626). 
![Parts for JST PH 2.0 extension cable](https://raw.githubusercontent.com/KravitzLabDevices/FED3/main/photos/JST2.png)

Watch out when buying these parts from Amazon and make sure to read the reviews, apparently the polarity (red/black wire locations) can be reversed from some suppliers. Solder the JST female pigtail and male connector into the PCB and plug the cable into the Adalogger on the FED3. Now you have a battery extension that makes it much easier to swap out the battery!
![Assembled JST extension cable](https://github.com/KravitzLabDevices/FED3/blob/main/photos/JST3.png)
![Extension cable installed in FED3](https://raw.githubusercontent.com/KravitzLabDevices/FED3/main/photos/JST4.png)

