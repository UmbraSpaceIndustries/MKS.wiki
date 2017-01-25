*** NEEDS TO BE UPDATED FOR MKS 0.50 ***
---
---
#Converters

Whenever a part changes one resource into another, it's using a converter.  Some have only one, while some have up to three.  This page will explain all the different converters, and help you understand their relationships.  For an at-a-glance mathematical reference, please see [this sheet](https://docs.google.com/spreadsheets/d/1CBh6OPvjKjI6SW3rmLt14mUWgv9FEbdCsMQ7PTXK7XU/edit?usp=sharing) maintained by SirReality off-site.

![](http://i.imgur.com/cylCAPM.png)
_[click here for full size chart](http://i.imgur.com/cylCAPM.png)_

##Life Support
Some converters will help your Kerbals live longer by making `Supplies` for them via multiple methods, but always needing `Fertilizer`.  Nom-O-Matics directly back-convert `Mulch` into `Supplies`, Agriculture/Agroponics convert `Mulch` into `Supplies` as well while also consuming `Machinery`, and Aeroponics uses `Substrate`, `Water`, and `Machinery`.  The charts below details the parts capable of these reactions.  For Reference, Kerbals themselves convert 0.00075 `Supplies` into `Mulch` each second (or 16.2 per 6-hour day).

Part|EC|Supplies|Mulch|Fertilizer|Substrate,Water|Dirt|Machinery*   
---|---|---|---|---|---|---|---|---|--- |--- 
Nom-O-Matic 5000|-5|+0.001275|-0.001125|-0.00015
Nom-O-Matic 25000|-20|+0.0051|-0.0045|-0.0006
MK-V Agriculture|-3|+0.00225|-0.0020|-0.00025||-0.01|-0.00001
OKS Agriculture|-6|+0.00045|-0.00040|-0.0005||-0.01|-0.00002
UKS Aeroponics|-12|+0.00250||-0.000025|-0.005||-0.000001
*=Also produces equal amount of Recyclables.

And here's that same chart in daily use:  

Part|EC|Supplies|Mulch|Fertilizer|Substrate & Water|Dirt|Machinery   
---|---|---|---|---|---|---|---|---|---|--- 
Nom-O-Matic 5000|-108,000|+27.54|-24.3|-3.24
Nom-O-Matic 25000|-432,000|+110.6|-97.2|-12.96
MK-V Agriculture|-64,800|+48.6|-43.2|-5.4||-216|-0.216
OKS Agriculture|-129,600|+9.72|-8.64|-10.8||-216|-0.432
UKS Aeroponics|-259,200|+54||-0.54|-108||-0.0216
*=Also produces equal amount of Recyclables.


#Raw Materials
Life support can only last so long without new materials brought in.  If you have a distant base (or are just too lazy to mount resupply missions), you'll need to extract raw materials at the base site.  While not technically converters, these items convert the ground under your Kerbals' feet into useful ingredients, based directly on the local concentration at that site.  The portable Strip-Miner will be your first unlock in this area, with all others unlocking simultaneously later.

Note that this table is transposed with parts on the top, and resources descending, for ease of readability.


Resource|MEU-250|MEU-500|MEU-750|Strip-Miner
---|---|---|---|---
Water|||Y|
Dirt|Y|||Y
Hydrate|Y
Gypsum|Y
Uraninite||Y
MetallicOre||Y
Mineral|||Y|
Substrate||Y
RareMetals||Y
ExoticMinerals|||Y|

##Intermediate Processing
Whether you are Crushing and Sifting (for Fertilizer/Water/Raw Materials), or Refining & Smelting (for Metals/Chemical/Polymers), you have to do something to those Raw Materials to make them usable in your production line.  In all cases, the Mk-III will yield 10x the finished product at 1/10th the machinery use.

###Sifting and Crushing  
Part|Converter|EC|Fertilizer|Water|Raw Materials*|Gypsum|Hydrates|Dirt|Machinery**|Minerals|Ore   
---|---|---|---|---|---|---|---|---|---|---|---  
MK-V Crush-O-Matic|Fertilizer|-3|+0.025|||-2.5|||-0.00001|| 
MK-V Crush-O-Matic|Water|-3||+0.025|||-2.5||-0.00001||  
MK-V Regolith Sifter|Sifter|-3|||Y|||-10||
MK-III Industrial Regolith Sifter|Fertilizer|-18|+0.25|||-2.5|||-0.000001|| 
MK-III Industrial Regolith Sifter|Fertilizer|-18|+0.25||||||-0.000001|-2.5|
MK-III Industrial Regolith Sifter|Water|-18||+0.25|||-2.5||-0.000001||
MK-III Industrial Regolith Sifter|Sifter|-18|||Y|||-20|-0.000001||
Stock Convert-O-Tron 125 (Requires USI-LS)|Fertilizer|-30|+0.0025||||||||-2.5
\*=Provides resources based on planet average, if that resource is >2.5% globally  
\*\*=Also produces equal amount of Recyclables.

###Refining and Smelting
Part|Converter|EC|Metals|Chemicals|Polymers|Metallic Ore|Minerals|Substrate|Machinery*   
---|---|---|---|---|---|---|---|---|---  
MK-V Smelt-O-Matic|Metals|-3|+0.025|||-2.5|||-0.00001
MK-V Smelt-O-Matic|Chemicals|-3||+0.025|||-2.5||-0.00001
MK-V Smelt-O-Matic|Polymers|-3|||+0.025|||-2.5|-0.00001
MK-III Mobile Refinery|Metals|-18|+0.25|||-2.5|||-0.000001
MK-III Mobile Refinery|Chemicals|-18||+0.25|||-2.5||-0.000001
MK-III Mobile Refinery|Polymers|-18|||+0.25|||-2.5|-0.000001
\*=Also produces equal amount of Recyclables.

##Industrial Production
Here is where you take your processed intermediates, and transform them into final usable products!  These machines  create the SecializedParts, MaterialKits, and Machinery that will make your base last for the ages, and can even use your accumulated Recyclables!
  
Part|Converter|EC|Specialized Parts|Material Kits|Machinery|Recyclables|Metals, Chemicals, Polymers|Rare Metals & Exotic Minerals|Machinery*  
---|---|---|---|---|---|---|---|---|---|---  
MK-V or OKS Workshop|Material Kits|-3||+2.835|||-0.25||-0.00001
MK-V or OKS Workshop|Machinery|-3|-0.1||+1||-0.3||
MK-III Fabrication|Specialized Parts|-12|+1|||||-0.5|-0.000001
MK-III Fabrication|Recycler|0.1||||-1|+0.3||-0.000001
\*=Also produces equal amount of Recyclables.

##Nuclear Power
If your solar panels aren't satisfying your requirements, and you have entirely too many shiny rocks building up, this is where you come to for reliable, large power!  By running mined Uraninite through a Centrifuge, you get small amount of EnrichedUranium.  Put that in an MKS Power Distributor and you not only get a lot of power, but a 2:1 ratio of DepletedFuel and Xenon gas (total equaling the EnrichedUranium input).  Finally, that DepletedFuel can be put into the Breeder reactor to get a small amount of Enriched Uranium back, ready to enter the cycle again!  Note that none of this touches upon Plutonium-238's use in the MK-V Power-Pack, which is nonrefuelable, nonreusable, and is consumed over time.

Part|Converter|EC|Uraninite|Enriched Uranium|Depleted Fuel|Xenon Gas|Machinery* 
---|---|---|---|---|---|---|---|  
MK-III Nuclear Fuel Processor|Centrifuge|-6|-1|+0.00085|||-0.000001
MK-III Nuclear Fuel Processor|Breeder|-18||+0.000425|-0.0017||-0.000001
MKS Power Distribution Unit|Reactor|+30||-0.00000012|+0.00000008|+0.00000004
\*=Also produces equal amount of Recyclables.
