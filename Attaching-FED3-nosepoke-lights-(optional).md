## FED3 nosepoke lights
Want multi-color controllable LEDs inside of the nosepokes?  Here is a simple mod to add them!  It costs ~$7 to get an individually controllable RGBW LED inside of each poke, and will require some SMD soldering but is a relatively simple mod.  You can purchase the PCB from Oshpark for ~$6 each in sets of 3:<br><br>
<a href="https://oshpark.com/shared_projects/JKrlNyqD"><img src="https://oshpark.com/packs/media/images/badge-5f4e3bf4bf68f72ff88bd92e0089e9cf.png" alt="Order from OSH Park"></img></a>

PCB design files are also [here](https://github.com/KravitzLabDevices/FED3/tree/main/Electronics/FED3_nosepoke_LEDs_addon_PCB) so you can use any PCB manufacturer.

Instructional video for this mod:<br> [<img src="https://raw.githubusercontent.com/KravitzLabDevices/FED3/main/photos/PokeLightPhoto.png">](https://www.youtube.com/watch?v=2TXF03GLWG8)


***
# Instructions
## 1. Purchase all parts:
Two Neopixel LEDs ($6 for a [10-pack from Adafruit](https://www.adafruit.com/product/2761))<br>
Two 10uF SMD capacitors (~6 cents each from [Digikey](https://www.digikey.pt/product-detail/pt/taiyo-yuden/TMK212BBJ106KG-T/587-2985-1-ND/2714178))<br>
Two 3mm clear plastic plugs available on [Amazon](https://www.amazon.com/gp/product/B08DNMKZRN). <br>
A ~3cm piece of wire (any) <br>
Solder and soldering iron (fine tip will be needed) <br>
![FED3 add on parts](https://raw.githubusercontent.com/KravitzLabDevices/FED3/main/photos/Pokelightparts.png)

## 2. Disassemble FED3 to get the circuit board out.  You will need to remove the FED3 electronics completely to do this mod.

## 3. Populate the PCB by soldering the two LEDs and capacitors onto it, and connecting G, 3V, and data line (the wire between the solder pad and LED8 no the FED3 PCB).  Video of this part is [here](https://www.youtube.com/watch?v=2TXF03GLWG8).
![FED3 addon board assembly](https://raw.githubusercontent.com/KravitzLabDevices/FED3/main/photos/Pokelightinstructions.png)

## 4. Drill 1/8" holes in FED3 housing and plug with plastic plugs before reassembly.  Re-assemble FED3.
![FED3 reassembled!](https://raw.githubusercontent.com/KravitzLabDevices/FED3/main/photos/Pokelightassembled.png)