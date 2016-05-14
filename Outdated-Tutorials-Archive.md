This page will serve as the repository for outdated Tutorials to clean up the Wiki as new code is pushed that make old guides inaccurate or unhelpful.

---
---
---

#One Kerbal


* [USI LS](#usi-ls)
* [TAC LS](#tac-ls)

---
## <a name="usi-ls" />USI Life Support
This is based on [USI Life Support](http://forum.kerbalspaceprogram.com/threads/116790) version 0.3.9 for KSP 1.0.5.

The bold values are produced by 1 Kerbal. The negative values are consumed by 1 Kerbal.

Resource | Units / Second | Units / Day (6h)
---------|-----------------|-----------------
`Mulch` | **0.00075** | **16.2**
`Supplies` | -0.00075 | -16.2
`ElectricCharge`]] | -0.01 | -216

---
## <a name="tac-ls" />TAC Life Support
This is based on [TAC Life Support](http://forum.kerbalspaceprogram.com/threads/40667) version 0.11.1.20. for KSP 1.0.2.

The bold values are produced by 1 Kerbal. The negative values are consumed by 1 Kerbal.

Resource | Units / Day (6h)
---------|-----------------
CarbonDioxide| **31,971**
Waste | **0,033**
WasteWater| **0,308**
Food| -0,366
Oxygen| -37,012
Water | -0,242
ElectricCharge| -306


---
---
---
# Resource Flow as of USI-LS 0.1.2 and UKS 0.31.4
![Old Life Support Chart](https://www.dropbox.com/s/ld3ktezzsh7bjrg/Prod_LifeSupport.png?dl=1)

### <a name="conversion-fuel" />Fuel Refining
The UKS Fuel Refinery handles off-world conversion of `Water` into `LiquidFuel`, `Oxidizer`, `Monopropellant`, and `LqdHydrogen`. It also handles conversion of `Uraninite` into `EnrichedUranium` and has a breeder reactor for the conversion of `DepletedUranium` into `EnrichedUranium`. `DepletedUranium` is a byproduct of the [[Power Distribution Unit|MK II – Life Support#pdu]], as is `XenonGas`. The breeder reactor has an economic efficiency of 33%, allowing an initial supply of `EnrichedUranium` to be extended by 50%.

![Fuel Refining](https://www.dropbox.com/s/ihqsd9oi4saeuf5/Prod_FuelRefinery.png?dl=1)

### <a name="conversion-ref" />Refining
The UKS Mobile Refinery converts `Substrate` into `Polymers`, `MetallicOre` into `Metals` with a small amount of `RareMetals` as a byproduct, and `Minerals` into `Chemicals` with a small amount of `ExoticMinerals` as a byproduct. `RareMetals` and `ExoticMinerals` currently have no production utility but are of high value and can be quite profitable if recovered at KSC. The refining supply chain primarily exists to support the fabrication chain.

![Refining](https://www.dropbox.com/s/qjafvpwqeysxk0s/Prod_Refinery.png?dl=1)

### <a name="conversion-fab" />Fabrication
The UKS Fabrication Module converts equal quantities of `Polymers`, `Metals`, and `Chemicals` into `Machinery` which is consumed in small quantities by nearly all UKS converters. The fabricator can also be used to produce `RocketParts`. If [Extraplanetary Launchpads](http://forum.kerbalspaceprogram.com/threads/59545) is installed, `RocketParts` can be used by the UKS Mobile Launch Platform or UKS Orbital Shipyard to construct vessels off-world. 

Additionally, the Recycler can convert `Recyclables`, produced in small quantities by nearly all UKS converters, or by having an engineer scrap parts, back into `Polymers`, `Metals`, and `Chemicals`. The Recycler has a 75% efficiency rate. There is currently no fully closed loop cycle without some form of ongoing resource extraction. Surface access to `Substrate`, `MetallicOre`, and `Minerals` is required for self-sustaining colonies.

![Fabrication](https://www.dropbox.com/s/2f2amhlem6pbp6h/Prod_Fabrication.png?dl=1)


---
---
---
# Tutorial 00   Jan 15
# The Basics

## MKS and OKS
USI Kolonization Systems come in two distinct flavors. MKS (Modular Kolonization System) and OKS (Orbital Kolonization System). If you hadn't guessed already, these are parts designed either to be landed for a base on the surface (MKS) or put into orbit to create orbital stations (OKS). Aside from where they're designed to operate, these modules are fundamentally the same, and provide capabilities ranging from basic life support and resource utilization all the way up to letting you build and refuel ships in your chosen location from the resources you utilize. 

Modules require Kerbals in the same base/station to operate efficiently, and there are even some modules that must be fully staffed to activate all their capabilities. 

Once your station or base is all set up and linked together, your Kerbals will share their time around the jobs that need to be done, so if you're just setting out, you needn't worry too much about making sure each module has a Kerbal in it. 

**Important!**
ALL modules (except the machinery plant, Colony Control Centre and Power Distribution Unit) must have Machinery and Spare Parts in them to function. The amount of available Machinery affects the efficiency of the module (50% Machinery = 50% efficiency), but running out of spare parts causing the module to stop functioning. Both are slowly consumed over time, so you will need to either resupply or use the more advanced modules to fabricate them on site. 

The Machinery plant only requires spare parts to function. 

# Features

## Life support: 
- Turn CO2 back into clean, fairly breathable Oxygen!
- Try out the latest health crazes while you work - recycle your own waste water back into something you can drink!
- Make your own fertilizer in space, and use it to grow your own food!

## Simple resource utilization:  
- Use all that dirt around your base to grow even more food!
- Extract water from planets to quench your Kerbal's thirst!
- Take the CO2 generated by growing plants and turn it back into breathable air!

## Intermediate resource utilization:
- Turn local minerals, ores and substrate (soil) into Polymers, Chemicals and useful Metals!
- Turn these resources into useful components, like structural, mechanical and electronic parts.

## Advanced resource utilization:
- Use structural, mechanical, and electronic parts to make replacement machinery for your modules, spare parts, and even rocket parts to build ships.

Sound good? Want to know more? Check out the first tutorial for a more in-depth how-to on your first orbital station!

[Insert Simple Flow Chart Here]

[Tutorial 01 - Your first station/base](https://github.com/BobPalmer/MKS/wiki/Tutorial-01-Jan-15)     
[-- 1. Basic Life Support Equipment](https://github.com/BobPalmer/MKS/wiki/Tutorial-01-Jan-15#1-basic-life-support-equipment)     
[-- 2. Typical Launch Payloads](https://github.com/BobPalmer/MKS/wiki/Tutorial-01-Jan-15#2-typical-launch-payloads)     
[-- 3. Getting Started - Orbital version](https://github.com/BobPalmer/MKS/wiki/Tutorial-01-Jan-15#3-getting-started---orbital-version)     
[-- 4. Getting Started - Ground version](https://github.com/BobPalmer/MKS/wiki/Tutorial-01-Jan-15#4-getting-started---ground-version)     

   
[Tutorial 02 - Basic Resource Utilization](https://github.com/BobPalmer/MKS/wiki/Tutorial-02-Jan-15)     
[-- 1. Basic Resources](https://github.com/BobPalmer/MKS/wiki/Tutorial-02-Jan-15#1-basic-resources)     
[-- 2. Finding Resources](https://github.com/BobPalmer/MKS/wiki/Tutorial-02-Jan-15#2-finding-resources)     
[-- 3. Using Resources - Landed](https://github.com/BobPalmer/MKS/wiki/Tutorial-02-Jan-15#3-using-these-resources---landed)     
[-- 4. Using Resources - Orbital Logistics](https://github.com/BobPalmer/MKS/wiki/Tutorial-02-Jan-15#4-using-these-resources---orbital-logistics)     

[Tutorial 03 - Intermediate Resources, Refueling & Maintenance](https://github.com/BobPalmer/MKS/wiki/Tutorial-03-Jan-15)      
[-- 1. Intermediate Resources](https://github.com/BobPalmer/MKS/wiki/Tutorial-03-Jan-15#1-intermediate-resources)     
[-- 2. Refueling](https://github.com/BobPalmer/MKS/wiki/Tutorial-03-Jan-15#2-refueling)     
[-- 3. Maintenance - Spare Parts and Machinery](https://github.com/BobPalmer/MKS/wiki/Tutorial-03-Jan-15#3-maintenance---spare-parts-and-machinery)     

[Tutorial 04 - Building and Launching Rockets](https://github.com/BobPalmer/MKS/wiki/Tutorial-04-Jan-15) (WIP)

---
---
---
# Tutorial 01 Jan 15
# Your first Kolonization

No matter whether you choose to build a base or a station, it's probably best to start at the beginning. Any venture will probably start with the basic life support modules, explained here. If you already know how the C3, Kerbitat, Aeroponics and PDU modules work, feel free to move on to the next tutorial - Resource Utilization. 

In this tutorial we'll look at:

1. [The Basic Life Support Equipment you'll be using](#1-basic-life-support-equipment)
2. [Typical Launch Payloads](#2-typical-launch-payloads) (to help get you started)
3. [Getting Started - Orbital version](#3-getting-started---orbital-version)
4. [Getting Started - Ground version](#4-getting-started---ground-version)

---
   
## 1. Basic Life Support Equipment
   
### The Colony Control Centre (C3)

![](https://cloud.githubusercontent.com/assets/10761194/5968807/e6cbee9e-a813-11e4-85a8-08d2d0452f06.png)![](https://cloud.githubusercontent.com/assets/10761194/5968806/e6c451de-a813-11e4-9ae3-c5975fd67689.png)

The Colony Control Centre is the central hub of any new station or base. It generates the punch cards that all the other modules require to operate. It only has one function: To serve as a command module for the rest of your base or station.

- Right click option: Start/Stop Command. Controls the generation of punch cards. Requires electric charge to function.   
   
---
   
### The Aeroponics Module

![](https://cloud.githubusercontent.com/assets/10761194/5968805/e6be7cdc-a813-11e4-8bad-486b7b21d3f4.png)![](https://cloud.githubusercontent.com/assets/10761194/5968821/e73e248c-a813-11e4-9105-8ff0d8874d94.png)

The Aeroponics Module houses the equipment for performing basic life support functions for your Kerbals. Here you can purify Carbon Dioxide into Oxygen, and turn Waste Water back into fresh Water. It's designed to work in conjunction with the Kerbitat, and can take compost (produced by the Kerbitat) and turn it into BioMass.

The Aeroponics Module cannot grow lots of edible plants without space to grow them in, and as such requires at least one Agriculture Module to operate. 

- Right click option: Start/Stop Air Circulator. Turn this on to convert CO2 into Oxygen.
- Right click option: Start/Stop Greenhouse. Turn this on to convert Compost into Biomass.
- Right click option: Start/Stop Purify. Turn this on to convert Waste Water back into Water.

**Requires Machinery and Spare Parts to function.** 
   
---
   
### The Agriculture Module

![](https://cloud.githubusercontent.com/assets/10761194/5968815/e711881e-a813-11e4-8c42-609757e27eb2.png)![](https://cloud.githubusercontent.com/assets/10761194/5968812/e6ee9462-a813-11e4-9cd0-a4409cbc07bc.png)

Agriculture modules don't have to be directly attached to the Aeroponics module, but do need to be connected to your station or base. All they require is to be attached and inflated to function. MKS and OKS versions provide for 2 and 5 Kerbals respectively, and the MKS version has the added benefit of being attachable by Kerbal on EVA (with KAS installed), so you can easily store multiple agriculture modules inside an [link]MKS Integrated Module Base[/link], for example.
   
---
   
### The Kerbitat

![](https://cloud.githubusercontent.com/assets/10761194/5968810/e6dad5e4-a813-11e4-8c99-2ccc62c58748.png)![](https://cloud.githubusercontent.com/assets/10761194/5968809/e6d1cd50-a813-11e4-92c4-b9a4d3fbca1d.png)

The Kerbitat, and associated habitation modules, are where your Kerbals will spend most of their spare time. There are facilities for Kerbals to relieve themselves when the situation requires, and basic cooking and food preparation. For obvious reasons these facilities are kept separate from one another. The waste collected is stored internally and turned into compost for supply to the Aeroponics module. Additionally, any edible plants supplied from the Aeroponics module can be prepared in the modest kitchen included. Like the Aeroponics module, the Kerbitat requires at least one Habitation module to operate.

- Right click option: Start/Stop Composter. Converts Waste into Compost.
- Right click option: Start/Stop Habitat. Converts Biomass into Food. 
   
**Important: Does not have any storage for Biomass or Compost!**
**Requires Machinery and Spare Parts to function.**
   
---
   
### The Habitation Module 

![](https://cloud.githubusercontent.com/assets/10761194/5968817/e71e6f16-a813-11e4-8618-ff6f01f11c8a.png)![](https://cloud.githubusercontent.com/assets/10761194/5968813/e6fdc752-a813-11e4-9f14-1427ab024a3a.png)

The Habitation Module does not have to be directly attached to the Kerbitat to function, it just needs to be connected to your station/base and inflated. Like the Agriculture module, it comes in a KAS-attachable MKS version, or standard OKS inflatable version that provide space for 2 and 10 Kerbals respectively. 

---

### Pioneer Module - Life Support

![](https://cloud.githubusercontent.com/assets/10761194/5968820/e7356216-a813-11e4-9fe4-1ed2fa09bdb2.png)

This pioneer module holds some life support supplies, and importantly, provides storage space for the Biomass and Compost produced by your Aeroponics module and Kerbitat. You can do without it if you're taking other Life support supplies, but you'll still need somewhere to store the Biomass and Compost!

---

### The Power Distribution Unit (PDU)

![](https://cloud.githubusercontent.com/assets/10761194/5968819/e72fd94a-a813-11e4-9bd3-48c79e3d4806.png)![](https://cloud.githubusercontent.com/assets/10761194/5968818/e7263160-a813-11e4-9b17-d87fca45d673.png)

The PDU is essentially a small nuclear reactor, capable of providing enough power to run a fully functional base or station. It comes with a supply of Enriched Uranium which is gradually turned into Depleted Uranium over time, and scales production to meet demand. 

- Right click option: Start/Stop PDU. Starts or stops the power supply, and consumption of Enriched Uranium. 
   
---
   
## 2. Typical Launch Payloads

### Orbital

For a basic station supporting 10 Kerbals, you will need:
- 1x Colony Control Centre
- 1x Kerbitat
- 1x OKS Habitation Ring (Inflatable)
- 1x Aeroponics Module
- 2x OKS Agriculture Modules (Inflatable)
- 1x Power Distribution Unit (OR an alternative power source)
- 1x Pioneer Module - Life Support

**The Kerbitat and Aeroponics Module require Machinery to work!**

Fully loaded with the necessary machinery, all this weighs around 42 tons, or about 27 tons without the Machinery (which can be sent separately - check [Tutorial 03 - Maintenance](https://github.com/BobPalmer/MKS/wiki/Tutorial-03-Jan-15#3-maintenance---spare-parts-and-machinery) for information). Feel free to split it up into separate launches and dock in orbit of your preferred planetary body!

Here's an example of a pre-assembled station in the VAB, using the OKS Hub and Station Tubes to provide some structure and spacing:

![](https://cloud.githubusercontent.com/assets/10761194/5968816/e714cfba-a813-11e4-8e93-8b72dc0a0600.png)

Make sure to max out the Machinery!

![](https://cloud.githubusercontent.com/assets/10761194/5968811/e6e0ef92-a813-11e4-9df0-4abed2806aea.png)

Note the size of the inflatable modules - be careful they don't collide when inflated:

![](https://cloud.githubusercontent.com/assets/10761194/5969016/544e0efa-a816-11e4-9242-50246b383089.png)

That's all you need! Aside from the Kerbals that is. You'll want to fill the modules with Engineers first, then scientists and pilots. The [Efficiency](https://github.com/BobPalmer/MKS/wiki/Efficiency) page will tell you why you want Engineers first, for now - you just do. Fill the modules up (you'll need eight Kerbals) and fire it into space.

The machinery and spare parts are very slowly consumed over time, so the station won't last forever, but it will support ten Kerbals for a long time. The modules above have enough spare parts to last around 8 Kerbal years. 

---

### Landed

An MKS Base requires the same basic modules, but can be more difficult to set up, requiring some EVA assembly with the use of KAS. The required equipment for a base supporting ten Kerbals is as follows:
- 1x Colony Control Centre
- 1x Kerbitat
- 5x MKS Habitation Dome (each one supports two Kerbals)
- 1x Aeroponics Module
- 5x MKS Agriculture Modules (each one supports two Kerbals)
- 1x Power Distribution Unit (OR an alternative power source)
- 1x Pioneer Module - Life Support
- A number (up to you!) of connecting tubes. I recommend the flex-o-tube, 4 for each module.

You may remember that the MKS Habitation Domes and MKS Agriculture modules have some advantages over their OKS counterparts; They can be stored in KAS-compatible containers, such as the MKS Integrated Module Base. 

Here is an example of a Kerbitat with a skycrane and a module base, with wheels attached to help positioning. The Module base can be used to contain the 4 flex-o-tubes and 5 habitation modules, which can be attached once landed. Note that the Module Base can also hold machinery and spare parts in addition to whatever the module itself is carrying - handy if you forgot Machinery on a previous module or want to make some lighter landings later:

![](https://cloud.githubusercontent.com/assets/10761194/5969015/54435c4e-a816-11e4-8eed-6071916052a4.png)

![](https://cloud.githubusercontent.com/assets/10761194/5969012/540f3112-a816-11e4-9361-b64f2e5a3104.png)

![](https://cloud.githubusercontent.com/assets/10761194/5969013/541ccb2e-a816-11e4-8641-8a0cab3af49b.png)

This skycrane can land a single fully-loaded module on Minmus, and with the module weighs just over 17 tons. Once there, it can even drive around to get closer if required. Note the wheels are positioned high enough so that the landing legs are lower when deployed.

Don't forget to save your module base as a subassembly to save time in future!

---

## 3. Getting Started - Orbital version

Once you have your station in orbit, position it accordingly for an appropriate glamour shot, and deploy the inflatable modules:

![](https://cloud.githubusercontent.com/assets/10761194/5969008/53b26eaa-a816-11e4-8c87-f66eab71a1f6.png)

If the Kerbals are not in the appropriate modules already, transfer them around by clicking on the hatches and fill up your modules. 

![](https://cloud.githubusercontent.com/assets/10761194/5969011/5401f11e-a816-11e4-83b9-961d99e46acd.png)

Next, Right click on each module and activate everything:

![](https://cloud.githubusercontent.com/assets/10761194/5969010/53f21abe-a816-11e4-9ff0-c2f53a93668a.png)

That's it! Each module will tell you it's how efficient it is working (check out the efficiency wiki page for more information on that) and it's current load (usage).

## 4. Getting Started - Ground version

First, land your modules in close proximity. Wheels are almost essential for positioning:

![](https://cloud.githubusercontent.com/assets/10761194/5970290/ef9cdfbe-a828-11e4-9f25-a1830aeb8ee9.png)

Line up your modules so that they're relatively close, and EVA a Kerbal. We'll use this Kerbal to connect the modules together. The basic steps are as follows, all done from a Kerbal in EVA:

1. Retrieve a flex-o-tube from a module base. 
2. Right click the carried tube and attach it to the module base. 
3. Repeat steps 1+2 for the other module you're attaching to. 
4. Link the two (attached) flex-o-tubes together by right-clicking each one and selecting 'link'.

The tubes function just like KAS pipe end points. You attach one end flex-o-tube to each module, then right click one, link, walk to the other one and right click, link again:

![](https://cloud.githubusercontent.com/assets/10761194/5970287/ef0771cc-a828-11e4-8831-14a9878de846.png)

![](https://cloud.githubusercontent.com/assets/10761194/5970289/ef4d5caa-a828-11e4-8e97-aa487f719066.png)

![](https://cloud.githubusercontent.com/assets/10761194/5970288/ef24fde6-a828-11e4-9381-7aa9c25c563b.png)

![](https://cloud.githubusercontent.com/assets/10761194/5970291/ef9db290-a828-11e4-952a-c99735e5b23d.png)

![](https://cloud.githubusercontent.com/assets/10761194/5970292/efa86262-a828-11e4-8c26-7a9d55af5883.png)

Provided the angles aren't too steep and it's not too far, a tube will link the modules together. 

![](https://cloud.githubusercontent.com/assets/10761194/5970293/efb11650-a828-11e4-8ff8-3f5cfa6e786a.png)

Once you have all your modules connected with tubes, you can start attaching and inflating the Habitation Domes and Agriculture Modules. The steps are very similar:

1. EVA a Kerbal
2. Retrieve an inflatable Hab Dome / Agriculture Module from a module base (You did remember to bring them, right?)
3. Right click the carried item, and attach to a module base (or an inflated module).
4. Deploy (inflate) the module

![](https://cloud.githubusercontent.com/assets/10761194/5970285/eef8e2c4-a828-11e4-97f5-641efb01e121.png)

![](https://cloud.githubusercontent.com/assets/10761194/5970281/ee625d0e-a828-11e4-8662-7d3995bb403b.png)

![](https://cloud.githubusercontent.com/assets/10761194/5970284/eef004a6-a828-11e4-9a34-1e53f79072b6.png)

You can daisy-chain Habitation modules and Agriculture modules to save attachment points, just be careful with how you position them as they may bounce around a bit depending on where you attach them!

![](https://cloud.githubusercontent.com/assets/10761194/5970282/ee67fc32-a828-11e4-94d6-1ab8bf85b9fa.png)

Once everything is attached and deployed, much like with the Orbital tutorial, you must put your Kerbals into modules (they just laze around in Habitation domes) if they're not already, and right click on each module to activate it's facilities. Once you've done that you should be up and running!

![](https://cloud.githubusercontent.com/assets/10761194/5970283/eea24c3e-a828-11e4-92c3-4e4c055e1170.png)

Finally, you may have noticed that MKS modules have a few extra options compared to OKS modules. 

- Deploying the module bases will extend the landing legs. 
- Dropping the anchor will adjust the vessel's centre of mass (where the camera looks) closer to the module with the dropped anchor, and turn physics off for the entire vessel. 
- Engaging the dampener will attempt to stop any and all bouncing/wiggling your base may experience. 

It is advisable to not use anchors and dampeners together, and only use the anchor once per vessel. 

---

Assuming everything's gone well you can breathe a sigh of relief and pat yourself on the back - your Kerbals are safe for now. 

Move on to the next tutorial if you want to find out how the USI Kolonization does resource utilization!


---
---
---
# Tutorial 02 Jan 15
# Basic Resource Utilization

Now that you have some basic life support up and running, the next logical step is to start using nearby resources to improve your Kerbal's new home!

In this tutorial we'll look at:

1. [Basic Resources](#1-basic-resources)
2. [Finding Resources](#2-finding-resources)
3. [Using these Resources - Landed](#3-using-these-resources---landed)
4. [Using these Resources - Orbital Logistics](#4-using-these-resources---orbital-logistics)

---

## 1. Basic Resources 

USI Kolonization Systems adds a lot of new resources that you can use, but they all come from four or five basic resources which are refined or processed further. 

A. Substrate   
B. Water   
C. Minerals   
D. Ore   

and if you have it installed (recommended):   
E. Karbonite    

We use these resources to make all the Tier 1 resources:   
- *Compost - from Substrate and Water   
- *Biomass - from Substrate and Water   
- Chemicals - from Minerals   
- Polymers - from Biomass and Substrate   
- Metals - from Ore   
   
### 1. Additional Life Support

Compost and Biomass have been covered in the previous tutorial - we can make these with the Aeroponics and Kerbitat modules. These modules operate in a closed system, so as long as we keep the modules supplied with Machinery and Spare Parts, the amount of Food, Water and Oxygen available from recycled CO2, Waste and Waste Water will remain fairly constant. So how do we make more?   

![](https://cloud.githubusercontent.com/assets/10761194/5981422/0226e6d2-a8b2-11e4-8a4c-9d195054fe80.png)![](https://cloud.githubusercontent.com/assets/10761194/5981423/024577aa-a8b2-11e4-9c3c-17b776030365.png)

The BioLab introduces two new production methods to _generate_ more life support resources:
- Substrate and Water -> Waste Water + Biomass + CO2
- Substrate and Water -> Waste Water + Compost + CO2   

By adding a BioLab to our base, with some drills to get Water, Substrate and Minerals, we can start adding BioMass and Compost into the closed system, which will slowly generate more plants, food, water and oxygen! How? Well:   

- The Water can come directly from the surface or from recycled waste water produced by the BioLab
- The Oxygen comes from the recycled CO2 generated by the BioLab
- Food (the slowest to generate) comes from the additional BioMass and Compost supplied to the Aeroponics and Kerbitat modules by the BioLab.   

### 2. Tier 1 Resources

So what about Chemicals, Polymers and Metals? 

![](https://cloud.githubusercontent.com/assets/10761194/5981439/03f54238-a8b2-11e4-8fea-5208d631f697.png)

The MK3 Mobile Refinery is the first of the MK3 modules we'll be using, introduced in MKS 0.22.0. They're big, they're shiny, and we'll eventually be using all of them, starting with this one. 

- Right click option: Start/Stop Metals. Makes Metal (and a little Rare Metals) from Ore.
- Right click option: Start/Stop Polymers. Makes Polymers from Biomass and a little substrate. 
- Right click option: Start/Stop Chemicals. Makes Chemicals (and a little Exotic Minerals) from Minerals.    

We'll look at how these resources are used later on. First off, you'll need to know how to find them.

## 2. Finding Resources

### 1. Resource generation - What are your chances?

At the time of writing, locating resources is undergoing a change. I'll cover the old method which will be familiar to people who have used ScanSat/Kethane/Resource Overlay before. I'll also cover the new method, which will be in Karbonite 0.5.4.    

There are a few things you need to know about USI Kolonization Systems and the mods it comes with. 
- Resources are generated by RoverDude's "Regolith" mod. 
- The resources are **randomly generated** by Regolith for each KSP game you start (i.e. each save file).
- Resources are generated by **biome**. 
- There is **variation** within each biome.    

The simplest way to explain this is with an example. On Minmus, you could have Minerals in the lowlands but not the highlands. If it's in one of the lowlands, it's in all of them. Then again, it might be the other way around. Or both, or neither. It's random, based on the % chance of that resource being there. The odds are pretty good - as follows:

- Minerals: 70%
- Substrate: 70%
- Ore: 70%
- Water: 20%
- Karbonite: 70%

The amount present will typically be between 0.001% and 10%, but **10% is usually the limit**. That might seem low, but it's actually pretty reasonable. **There are also exceptions** - there is a 100% chance of finding Karbonite in Jool's atmosphere, for example.    

So how do we find them?    

### 2. Scan your preferred planetary body with a Satellite

If you've never used Kethane, ScanSat, or any planetary scanning before then this is for you. If you have, skip to the next section which discusses the new method of finding planetary resources.   

We're going to make a quick and dirty satellite, and launch it into a scanning (polar) orbit around the Mun, and check out the cool maps ScanSat makes for us. First, we attach a Planetary Survey Camera to a simple satellite. Here's one ready in the VAB. 

![](https://cloud.githubusercontent.com/assets/10761194/5981447/0552f5c6-a8b2-11e4-849c-658aa914ebab.png)

It helps to put a Karbonite scanner (the KA-100 detection array) and basic radar scanner as well, so you can correlate the deposits with mountains, flats, slopes etc:

![](https://cloud.githubusercontent.com/assets/10761194/5981441/0432dd64-a8b2-11e4-9782-5b3d541c726e.png)    

Next, we put it into a polar orbit. Why? Well, if we put it into a 0 degrees orbit, it'll only scan the equator. That's no good. So we'll put it into a polar orbit, about 90 degrees (I use 85-86). To find the best altitude, check the tooltip information on each scanner. 

![](https://cloud.githubusercontent.com/assets/10761194/5981442/0464fdb2-a8b2-11e4-855e-cd4a355feaf6.png)

Next, we deploy the scanner. Notice the tool tip information:

![](https://cloud.githubusercontent.com/assets/10761194/5981443/047e140a-a8b2-11e4-8d32-f74f3ff42888.png)

This shows you abundances at your current location. With ScanSat installed, you can start resource scanning and generating maps for later use. Let it run for a while, and use the map to find the resource hotspots. If you don't you'll have to remember roughly where the good spots were and make a landing there later (so ScanSat is definitely recommended). The purple spots below indicate the good mineral deposits:

![](https://cloud.githubusercontent.com/assets/10761194/5981444/0504cc3e-a8b2-11e4-98ef-f2cdc7da099a.png)

I also use MapResourceOverlay, which shows the resources overlayed directly onto the planet:

![](https://cloud.githubusercontent.com/assets/10761194/5981445/053cbee6-a8b2-11e4-9303-253f8de2ad0e.png)

Check out the resources in turn and identify a spot that has decent amounts of Substrate, Minerals, Water and Ore. 

### 3. Finding Resources - the new method. 

Although not yet implemented, I'll use this as a placeholder to describe how the new method will work. It's very similar to what we've just gone over, but there are important changes. Essentially: 

- Scanning from orbit will show the lowest percentage of that resource present. Basically, if it's on the planet or not. 
- Your first landing will unlock the **average % abundances in each biome**. It will not show variances inside each biome, just the average in each biome.
- Landing in a specific biome will show the variances within that biome (i.e. all the lowlands if you land in the lowlands).

So if your first landing is on the Mun at the highlands, you will see the variances of resources within the highlands, and average % values for all other biomes. 

If it doesn't make sense yet, don't worry, a full tutorial will be up later. 

## 3. Using these resources - Landed 

So, we've found all this stuff, now we have to get it. Using the base I put down in the first tutorial, I've prepared a Biolab and MK3 Mobile Refinery for transport to Minmus:

![](https://cloud.githubusercontent.com/assets/10761194/5981452/0668f2ee-a8b2-11e4-8460-f4020e721c41.png)
![](https://cloud.githubusercontent.com/assets/10761194/5981453/06c9790c-a8b2-11e4-9be2-9448df1ac787.png)

There's a simple checklist you can use when setting up or adding to a station or base:
- Does my new module have enough **Machinery + Spare Parts**?
- Do I have **storage** for the required resources, intermediate and end products?
- Can I **attach** it?
- Do I need to bring more **Kerbals**?

Neither of the modules I'm shipping can store Tier 1 resources, so I'll need a couple of storage modules as well. I chose the Inflatable Storage Modules, and for convenience I just put one on top of each module to save on transport. They can just as easily be shipped and attached separately! I'm not taking any more Kerbals this time, I'll just take some Kerbals out of the full modules and sacrifice some efficiency for now.    

![](https://cloud.githubusercontent.com/assets/10761194/5981449/05dd63c8-a8b2-11e4-991b-274bf1434086.png)

Next we land them, and attach. If you're not sure how to do this, check the previous tutorial. Here it is all set up. I've gone with the quick and dirty approach to getting a MK3 on the ground. There are much neater, nicer ways!

![](https://cloud.githubusercontent.com/assets/10761194/5981437/03ceb154-a8b2-11e4-8c3b-328f4599022f.png)

Finally, we activate the drills, and turn on our modules:

![](https://cloud.githubusercontent.com/assets/10761194/5982051/53761c74-a8b7-11e4-9713-ad2bf92bea37.png)

![](https://cloud.githubusercontent.com/assets/10761194/5981436/03acccd8-a8b2-11e4-8d6e-2c1484616cc1.png) 

Total new equipment:
- Biolab
- MK3 Mobile Refinery
- MEU-500 Ore/Substrate/Uraninite Drill
- MEU-750 Water/Minerals Drill
- Minerals/Substrate/Ore Storage
- Chemicals/Metals/Polymers Storage
- A number of flex-o-tubes
   
That's it!
   
We're now producing more Life support resources from local materials, and have started our production of Tier 1 resources. You can add extra storage for Life Support resources to take advantage of the new production - by now you should know how. 

## 4. Using these Resources - Orbital Logistics

So you've opted instead for an orbital station, and have probably read through the last section and thought "How am I supposed to do that from orbit?". Well fortunately, USI Kolonization Systems has a solution for you. You'll still need the OKS versions of everything we've just used. Here's the short list of required equipment:

- OKS Biolab
- MK3 Mobile Refinery
- Minerals/Substrate/Ore Storage
- Chemicals/Metals/Polymers Storage
- A small amount of LFO to get you started
- And one other thing:

### The Logistics Hub

![](https://cloud.githubusercontent.com/assets/10761194/5981433/0358516c-a8b2-11e4-8f83-c79725aae462.png)

At a not-insignificant 15 tons, the Orbital Hub is a wonderful piece of equipment designed to make the life of a station commander that much simpler. What does it do? I'm glad you asked. It allows **the transfer of resources within the same SOI** (Sphere of Influence) for a small cost in LFO / Karbonite. It contains a small number of computer-controlled drones that will ship resources between any two locations you choose - all you have to do is pay the cost of transport in LFO or Karbonite. 

**It does not let you transfer between different planets (e.g. Mun to Kerbin orbit), only within the same SOI - e.g. Munar orbit to the surface of the Mun, and you cannot transfer Karborundum (from K+) with the Logistics Hub.  If the destination vessel changes orbit more than 10% after the transfer is initiated, the transfer will be _LOST_.**

So how does it work?

First, you need to attach one to your station. As you're shipping it up, you might as well bring a spare tank of LFO to get you started shipping materials, and some storage for the mined and Tier 1 resources. The Inflatable Storage modules are a good choice, just use the texture switch in the VAB to choose what storage you want:

![](https://cloud.githubusercontent.com/assets/10761194/5981448/0565f810-a8b2-11e4-89cc-958d09bd99aa.png)

Here's the station I built earlier with the new modules attached. Don't forget - you also need the Biolab and MK3 Mobile Refinery to do the processing, complete with Machinery and Spare Parts!

![](https://cloud.githubusercontent.com/assets/10761194/5981440/040dc8b2-a8b2-11e4-8e2d-79b72b4f7e0d.png)

Now, we need somewhere to get the resources from. For this, all you need is a suitably designed Mining ship (probe-controlled is fine).

![](https://cloud.githubusercontent.com/assets/10761194/5981434/036df29c-a8b2-11e4-8f26-7586a09adec7.png)

All it needs is some storage for Minerals, Substrate, Ore and Water (Karbonite as well if you can find a place with all that!). Don't bother designing it to take off again, it just needs to land, drill, and store. The equipment list for this miner is:

- MEU-500 Ore/Substrate/Uraninite Drill
- MEU-750 Water/Minerals Drill
- Karbonite Drill (optional)*
- Karbonite Converter (optional)*
- Karbelectric Generator (optional)*
- Storage for Ore, Substrate, Minerals, Water and Karbonite
- landing legs, an engine, fuel, probe core etc 

One short journey later and it's landed on Minmus, the planet my station is orbiting. The drills are deployed and the storage tanks are filling up.    

![](https://cloud.githubusercontent.com/assets/10761194/5981435/0382170e-a8b2-11e4-9b87-6e006f1353fd.png)    

Fast forward, and the miner is full. Time to ship to orbit! Switch to your station, and select the "Kolony Logistics" option from your Logistics hub:

![](https://cloud.githubusercontent.com/assets/10761194/5981425/02826eee-a8b2-11e4-8f13-e96889f81922.png)    

Use the interface to select the source and destination, as well as exactly what resources you want to transfer:

![](https://cloud.githubusercontent.com/assets/10761194/5981426/029380f8-a8b2-11e4-8ffe-25d6d233cd57.png)
![](https://cloud.githubusercontent.com/assets/10761194/5981427/02a55aee-a8b2-11e4-97fc-a8679ba671a0.png)
![](https://cloud.githubusercontent.com/assets/10761194/5981428/02c3a2e2-a8b2-11e4-956a-ea53252d1a99.png)    
You have to click 'set' for each resource once you have entered the amount to transfer. When finished, the cost in LFO/Karbonite is deducted, and you can see how long it will take:

![](https://cloud.githubusercontent.com/assets/10761194/5981429/02f4e096-a8b2-11e4-823c-9b4df44478f3.png)
![](https://cloud.githubusercontent.com/assets/10761194/5981430/031520ae-a8b2-11e4-958b-9b6288e1fa38.png)    
Fast forward a bit, and the resources are transferred to your station!

**Important: If the vessel receiving the resources is not the active vessel when the time is up the resources may be lost!**

![](https://cloud.githubusercontent.com/assets/10761194/5981431/032c5ef4-a8b2-11e4-877f-c951d692a010.png)

There we go. Orbital Logistics 101! We have successfully put a Logistics Hub, Storage, and additional modules into orbit, landed a miner and transferred resources to an orbital station. Congratulate yourself, turn on all your modules if you haven't already, and transfer more resources if you want.    

Be aware that when you transfer resources from a ship using this method, you will have to switch to the mining vessel for it to fill up again. It will not automatically drill in the background - not yet at least. Bear in mind that the smaller your storage, the more often you will have to transfer to keep up with the rate of consumption for your station. By using large storage spaces on your miner and station, you can get away with transferring resources much less frequently.     

The Logistics hub does not have to be deployed in Orbit either - it will work just as well as part of a base on the ground.   

When you're ready, feel free to check out [the next tutorial on Intermediate Resources](https://github.com/BobPalmer/MKS/wiki/Tutorial-03-Jan-15). 

---
---
---
#Tutorial 03 Jan 15
# Intermediate Resources, Refueling & Maintenance

So far we've established a station/base, found and harvested resources, started processing them and developed some improved life support functions. In this tutorial we'll look at:

1. [Intermediate Resources](#1-intermediate-resources)
2. [Refueling](#2-refueling)
3. [Maintenance - Spare Parts and Machinery](#3-maintenance---spare-parts-and-machinery)
     
If you're reading this I will assume you know how to establish a base, add and attach modules, harvest resources etc. If you're not sure about any of that, check out the previous tutorials.      

**Remember, before you launch any new payloads for your station/base, use the checklist:**
- Does my new module have enough **Machinery + Spare Parts**?
- Do I have **storage** for the required resources, intermediate and end products?
- Can I **attach** it?
- Do I need to bring more **Kerbals**?
     
## 1. Intermediate Resources

So you've managed to create some Metal, Polymers and Chemicals. Congratulations. The next step in the production chain is turning these into useful components that you can use to make pretty much everything else in USI Kolonization Systems. 

### The MK3 Fabricator

![](https://cloud.githubusercontent.com/assets/10761194/5989396/71e3f3b2-a97e-11e4-8bff-a04761924b7f.png)     

Welcome to the dawn of your industrial complex, starting with the MK3 Fabricator. It contains all the necessary equipment (providing you remember to include the Machinery and Spare Parts!) to turn all those basic resources into the intermediate Tier 2 resources - **Electronic, Structural and Mechanical Parts.** Everything else you'll need is fabricated from these parts; Machinery and Rocket Parts and made from these three resources. 

- Right click option: Start/Stop Electronic Parts. Made from Polymers and Chemicals. 
- Right click option: Start/Stop Structural Parts. Made from Metal and Polymers. 
- Right click option: Start/Stop Mechanical Parts. Made from Chemicals and Metal. 
     
Add one of these to your station or base, complete with the necessary storage for the parts you'll be making, and you'll be one step closer to a self-sufficient industrial complex. 
      

## 2. Refueling

Arguably one of the most important features of any station or base is creating the ability to refuel and replenish ships. Now that we've created additional Food, Water and Oxygen from local resources (check [the previous tutorial](https://github.com/BobPalmer/MKS/wiki/Tutorial-02-Jan-15) if you missed it), we'll look at the two ways we can use local resources to make Liquid Fuel, Oxidizer and more. 

### 1. Karbonite-based refueling

![](https://cloud.githubusercontent.com/assets/10761194/5989392/716cde80-a97e-11e4-975e-02a787108e6c.png)![](https://cloud.githubusercontent.com/assets/10761194/5989390/713dbfd8-a97e-11e4-98d6-54ce93f26d1a.png)![](https://cloud.githubusercontent.com/assets/10761194/5989391/7151a656-a97e-11e4-879f-9da0b540abce.png)     

The most straight-forward method of obtaining fuel is through the use of the Karbonite mod, developed to work with USI Kolonization Systems. The drills and converters will be familiar to anyone who's used Kethane or similar mods before. It works as follows:

- **Karbonite drills** extract the Karbonite from the surface
- **Karbonite tanks** store the extracted Karbonite
- **Karbonite converters** convert Karbonite into either Liquid Fuel or Oxidizer (or LFO mix, which does both at the same time)
- **Karbonite distillers** distill Karbonite into either Liquid Hydrogen or Monopropellant.     

The converters and distillers come in two distinct sizes; 1.25m and 2.5m. The 1.25m variants are much lighter, but much less efficient - converting at a ratio of about 8 Karbonite per 1 unit of LFO mix. The 2.5m variants are the most efficient, but at a significant cost in weight.     

Karbonite components are not manned modules, they're simple pieces of equipment that can be added onto your base or station to provide a cheap and easy method of converting local Karbonite into useful resources. All they require is power, and storage for the raw and finished resources. For more information, check out the Karbonite mod. 

### 2. The MK3 Fuel Refinery

![](https://cloud.githubusercontent.com/assets/10761194/5989389/7129025a-a97e-11e4-98c7-8863fa96f546.png)     

Not to be confused with the MK3 Refinery, the MK3 Fuel Refinery is capable of turning large quantities of water into either LFO mix (Liquid Fuel and Oxidizer) or LH2 and MP (Liquid Hydrogen and Monopropellant). Like all other USI Kolonization System modules, it must be manned, connected to your base/station, and have enough available Machinery, Spare Parts and storage for it's modules to work correctly. 
     
Additionally, the MK3 Fuel Refinery can assist the Biolab by creating additional Biomass from Substrate and Water. 

- Right click option: Start/Stop LFO. Converts large quantities of Water into LFO. 
- Right click option: Start/Stop LH2/MP. Converts large quantities of Water into Liquid Hydrogen and Monopropellant. 
- Right click option: Start/Stop Biomass. Converts Substrate and Water into Waste Water, Biomass and CO2.      

**A word of caution:** It is not advisable to leave the MK3 Fuel Refinery's modules activated and unattended. Each converter consumes 30 units of water per second, a total of 60 when running at 100% efficiency, more if the efficiency rating is higher. As Kerbals require Water to stay alive, it is advisable to have a large storage of water before using the MK3 Fuel Refinery as the conversion process **cannot be reversed**!

## 3. Maintenance - Spare Parts and Machinery

(WIP)

By now you've probably noticed that the modules you're using have much less spare parts available compared to the initial Life Support modules. The MK3 modules for example, may only have a few hundred days worth of spare parts when running at 100% efficiency. You may have also noticed something else:    

**All modules (except the Machinery Plant) slowly consume Machinery and SpareParts to function, converting them to recyclables in the process.**   

So eventually, you're going to need a way to replenish these spares, and replace the worn-out machinery that is slowly being used up. As your spare parts will probably run out first, and are not a resource that can be transferred between parts, lets look at replacing them first. 

### 1. EVA maintenance

Provided you have a suitable container of spares attached to your base, all you need is an engineer and a quick EVA to replenish these parts. Just EVA your engineer, walk over to the module, right click on it and select "perform maintenance". 

[wip]

This will transfer any spare parts and machinery from available storage to your module. 

**Note: At the time of writing this feature only works with spare parts from radial supply tanks and Inflatable Logistics Modules**

### 2. Automatic Transfer

![](https://cloud.githubusercontent.com/assets/10761194/5989395/71bcbd88-a97e-11e4-9985-4eef7d35dcd0.png)     

Introducing the MK3 Mobile Repair Shop. This module can recycle your recyclables, and create spare parts out of Metals, Polymers and Chemicals. In addition to this, **if the module is fully manned, it will automatically distribute Spare Parts to all the attached modules.**    

- Right click option: Start/Stop SpareParts. Creates Spare Parts out of Metal, Polymers and Chemicals. 
- Right click option: Start/Stop Recycle: Convert Recyclables back into Chemicals, Polymers and Metal. 
     
Simply add one of this to your station/base and you'll never have to worry about spare parts again - provided it's kept supplied of course!    

But what about Machinery, I hear you ask?

![](https://cloud.githubusercontent.com/assets/10761194/5989393/717e9238-a97e-11e4-8b70-8622ba416acf.png)     

The MK3 Machinery Plant, for all your Machinery needs. This module can take all those Electronic, Structural and Mechanical parts you've been making and turn them into Machinery and Rocket Parts. As Machinery can be transferred between parts, it will automatically fill up all available storage spaces as they're produced, so you don't have to worry about manually transferring or going on EVA.       

- Right click option: Start/Stop Machinery. Makes Machinery out of Electronic, Structural and Mechanical Parts. 
- Right click option: Start/Stop Rocket Parts: Makes Rocket Parts out of Electronic, Structural and Mechanical Parts. 
     
---

There we have it. We've introduced intermediate Tier 2 resources, discussed refueling options and introduced two additional modules to make your station/base more self-sufficient.     

Move on to the [final tutorial](https://github.com/BobPalmer/MKS/wiki/Tutorial-04-Jan-15) to find out how to use those Rocket Parts!

---
---
---
#Tutorial 05 Jan 15
### Proxy Logistics
**This is only a rough walkthrough and will be expanded/clarified at a later date**

The Proxy Logistics feature on the MKS Inflatable Storage Modules allows the transfer of resources between vessels without docking or otherwise connecting them as long as they are within 2,000 meters of each other, and landed. These transfers are done automatically by the mod, drawing from any Proxy logistics container in range bring itself to 1% capacity (2000 Units of space means a 20 units goal for the ILM to maintain). If enough resources does not exist in local ILMs, it will balance the units spreading existing resources evenly.

This feature allows for bases to be built near biome boundaries, with separated landed mining vessels transferring materials back to the base.  Small invisible solar powered rovers are handling the resource delivery in the background.  This can also be used for bases not using KAS/Flex-o-tubes or Kerbitrail Tubes to transfer resources between landed base vessels, including punchcards (using the specified antennas below).

For the feature to be active, each vessel must have an ILM storage container. Any resource stored in the ILMs will be available for transfer between matching resource tanks automatically. 
Note: matching ILM container types is not required, matching resource is. If you have an Agriculture/Mining ILM on one side, and a Life Support ILM on the other, you will still have automatic transfer of the only matching resource, Water. This means you will generally still want to match ILM types for full effectiveness.

Manual transfer of resources from one specific vessel to another isn't possible. But by transferring from the ILM storage to a storage tank on the vessel, you can pull extra resources onto a specific vessel from local ILM storage. As the ILM empties, it will draw from the other vessels in the area trying to maintain it's 1% minimum.

ILM modules will not draw from regular storage tanks or other resource storage on any vessels, if you wish to make a resource available for transfer, it needs to be in the ILM.

Currently (0.22.8) 2 of the stock antennas are capable of Proxy Logistics, the Comms DTS-M1 and Communotron 88-88. These function in the same way as the ILM storage containers, with the exception that they only transfer Punchcards. 

