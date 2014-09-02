### Mission 1 - An Orbital Outpost

To keep things simple, we'll start with OKS vs. MKS.  Space stations are generally easier to build than planetside bases, there are fewer components, and we don't have to worry about location.  Our goal is to build an orbital outpost orbiting Kerbin that can furnish all of the life support needs for a pair of Kerbals, and ensure it has enough spare parts on hand to last ten plus years (this is only about 30t of supplies).

So while our first outpost will not be a 100% closed system, it will be incredibly efficient, and still require less than half of the resources shipped in as a corresponding base depending on TAC alone (even one that has 90% efficient recyclers for oxygen and water!).

For reference, here's a diagram of how Life Support in MKS works (the different modules are explained below)

**Note for the picture below**: in the latest version the Greenhouse is called "Aeroponics Module" and the Terraformer does no longer exist and it's Purify functionality is now available via the Aeroponics Module.

![](http://i.imgur.com/0X4IIya.png)

#### Preparation
In order to create an Orbital Outpost you will need to lift about a minimum of 3 tons of payload per launch into orbit. However it is much more efficient on time and funds if you can launch a 23 ton payload (module filled with resources, more below).

Launches are possible by the time the OKS modules are unlocked, but things become much easier after obtaining the Mainsail or better engines. You may choose to wait until then to start station assembly.

#####Station location

While space stations can be created at any altitude about 70KM an easier altitude is 200KM. This allows you to circularize launches at 125KM which provides for a reasonable ability to time accelerate in order to line up a transfer to the station at any time.

####Mission Payload

Note:  All of these are OKS components, not MKS components.  This is especially important for the Kerbitat, Aeroponics Module, and the inflatables as the station versions have a larger capacity (and are also a lot larger) than their planetside counterparts.

![](http://i.imgur.com/jHRloF8.png)<br>
*OKS modules in the “Utility” tab.*

#####Launch Module Configuration
At this point you should choose if you will launch empty or full modules. Empty modules weight about 3 tons while full modules weight about 23 tons. In most case you will want to launch full modules as they will need the resources in order to function however these can be added later if desired or manufactured for advanced players.

For most modules Basic Machinery is required. They will need the full amount in order to function. Once added, however, the resource is not consumed. Think of the module itself like an empty computer case and the Basic Machinery like your CPU, graphics card, etc.

![](http://i.imgur.com/pHCKDdK.png)<br>
*Basic Machinery can be loaded into the module in the Vehicle Assembly Building (VAB) by right-clicking the part and dragging the bar to full.*

You will also need to setup the modules so they can be connected together in orbit. My favourite configuration is to put 2 OKS Module Caps and 2 Docking Ports on each module. The OKS Module Caps are purely aesthetic. For other options see the [Connecting Parts](https://github.com/BobPalmer/MKS/wiki/Tutorial_01#connectivity-parts) tutorial.

![](http://i.imgur.com/vAyGqmh.png)<br>
*Module with OKS Module Caps and Docking Ports.*

#####1 Kerbitat

![](http://i.imgur.com/eJuONu8.png)

The Kerbitat handles some basic life support conversions, by converting biomass into food, and converting waste into compost. As of 0.19 the Kerbitat also took over the Terraformer's role as a water purifier, turning waste water back into water.

#####1 Inflatable Hab-Ring

![](http://i.imgur.com/LldiVcp.png)

This is the Kerbal living quarters, and you will need one of these per ten Kerbals.  In most cases, you just need one of these

#####1 Aeroponics Module

![](http://i.imgur.com/1Vlf2xJ.png)

This module takes in CO2, Water, and Compost, and produces Oxygen, Biomass, and WasteWater, thus handling the balance of life support not covered by the Kerbitat.

#####1 Inflatable Agriculture Module

![](http://i.imgur.com/PzDJjEz.png)

Like the Hab Ring, you will need one of these for the actual plant-growing space for the Aeroponics Module.  Each inflatable module can support five Kerbals (so a ten-Kerbal station would have two of these, and one hab ring).

#####1 Terraformer

![](http://i.imgur.com/x6qh58c.png)

The Terraformer is deprecated, and its purify function has been taken over by the Kerbitat in both OKS and MKS configurations.

#####1 Power Distribution Unit (PDU)

![](http://i.imgur.com/p0hyN60.png)

This module will provide most of our power via a very large radioisotope thermoelectric generator.

Alternatively, large solar arrays can also fit the bill if your orbit is high enough to get sufficient sunlight to run your OKS generators during the times the sun is blocked.  Plus they look cool.

#####1 Colony Command Center (C3)

![](http://i.imgur.com/9QEshKb.png)

All of the modules above require computing power in the form of the PunchCard resource.  This resource is produced by the C3 module.

#####3 inflatable Storage Units - Life Support, Equipment, and Mining/Agriculture

![](http://i.imgur.com/LDxlMQ8.png)

We will need storage space - both for general supplies, but also to store intermediary products. For this, the ISU is the most efficient package, so we will pack three of them, each with one of the three configurations noted above.

You will likely want to launch some extra Life Support resources depending how long you want your station to run without relief.

#####Stocking Modules
If you chose not to stock modules in the VAB with resources you will need to launch these as well. In short, we will need:

* 2700 basic machinery
* 750 enriched soil

These can be launched with multiple Storage Tanks. Be sure to fill them with the correct resources in the VAB. The Equipment tank for basic machinery and the Mining/Agriculture tank for enriched soil.

![](http://i.imgur.com/iVhTNX3.png)

Also, since all OKS modules slowly consume spare parts and repair supplies, you will want a stockpile of ReplacementParts. PatchKits, and RepairParts. A ton of each will last us over a decade, so this is a pretty easy requirement. These can be launched with the Storage Tank - Equipment.

And finally, include two Kerbals with very low stupidity values (this affects efficiency), and get all of this stuff to orbit. You will very likely need multiple launches, as these can be bulky components.

Once in orbit, assemble your base based on the connectivity parts and techniques from the last tutorial. When done, your base should look something like this:

![](http://i.imgur.com/0tGv7k2.png)

####Activating Modules
Once assembled and stocked on resources you will need to activate the modules in order to get your station operational.

Each module will have functions to activate and will indicate the status to help with troubleshooting.

#####Governor

Each module has a Governor which should be activated in most cases. This limits efficiency to 100% and saves on power consumption. If your Kerbals have low stupidity and you don’t turn this on you can get up to 250% efficiency to produce outputs faster but use more power and resources. Think of this like an overdrive option.

#####Kerbitat

![](http://i.imgur.com/VIABk74.png)

Activate the Composter (converts Waste into Compost for the Aerophonics Module) and the Habitat (converts BioMass from the Aerophonics Module into Food)

#####Aeroponics Module

![](http://i.imgur.com/Ho1Mmh5.png)

Activate the Greenhouse (converts Compost to Biomass and CO2 to Oxygen)
The Air Filter is not needed in an Orbital Station but is part of the module as it can be used on ground stations. It allows the unit to operate without CO2 but no longer produce oxygen for places like Kerbin.

#####Inflatable Agriculture Module

This simply needs to be Deployed

#####Terraformer

![](http://i.imgur.com/UHj7Wnc.png)

Activate Purify (converts Waste Water to Water)

Cultivate is primarily for a ground base to create Enriched Soil. LFO->H2O and KaO3->H2O convert liquid fuel or Karbonite into Water.

#####Power Distribution Unit (PDU)

Simply activate it if you need more power

#####Colony Command Center (C3)

Simply activate it to create punch cards.