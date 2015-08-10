# UKS MK-II Modules (Life Support)
_This is based on source code for [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_

* [Overview](#overview)
* [Pioneer Module](#pioneer)
* [Power Distribution Unit](#pdu)
* [Habitation Ring](#habitation)
* [Workspace Modules](#workspace)
* [Aeroponics Module](#aeroponics)
* [Kerbitat](#kerbitat)
* [Agricultural Module](#agricultural)

## <a name="overview">Overview

This page will give you a brief description and usage of each individual MK-II modules. UKS MK-II modules are the starting point for new orbiting and ground stations. These are 2.5m parts and all modules have a ground base design (MKS) and an orbital design (OKS), and it is always best and recommended to use the proper version of MK-II parts for their environment.  MK-II parts will appear earlier in the tech tree and allow you to bootstrap a new station and later expand to support a large station as technology and new parts unlock. 

All MK-II modules are focused on general life support for your Kerbals and are necessary first steps before moving on to MK-III modules which are focused on resource processing and manufacturing.  Remember all Orbital (OKS) stations cannot be self-sufficient in terms of life-support although they can operate independently for extended periods, but they will always need some form of periodic resupplying either from Kerbin directly or from a nearby MKS ground base. If neither [USI Life Support](http://forum.kerbalspaceprogram.com/threads/116790-1-0-USI-Life-Support-ALPHA-0-1-0-2015-04-27) nor [TAC-LS](http://forum.kerbalspaceprogram.com/threads/40667-1-0-2-TAC-Life-Support-v0-11-1-20-5Apr) is installed, most of the MK-II parts will have limited utility beyond being some extra cosmetic parts for bases. All UKS parts will unlock at different points whether you are playing with the stock tech tree or are using the Community Tech Tree and are noted with each component.

--- 

_For more help on starting and building your bases see the page here._

_For information on resource production, please view this visual guide for all resource conversion processes available in UKS in the [Flowcharts page.](https://github.com/BobPalmer/MKS/wiki/WIP-Resource-Flowcharts)_

_For a detailed description of Life Support functions please see the  [[Life Support page|Life Support]] to understand how Kerbal life support works within UKS._

_For more detailed information on parts stats including mass, cost, conversion ratios of converters and more please see the [UKS Part Stats page](https://github.com/BobPalmer/MKS/wiki/WIP-UKS-Part-Stats-&-Conversion-Ratios)_

_Please review [[Workload Efficiency and Load of UKS Modules page|Efficiency and Load]] to understand how converter efficiencies operate in UKS._ 

This guide assumes [Community Tech Tree 2.1](http://forum.kerbalspaceprogram.com/threads/100385).

---
## <a name="pioneer">Pioneer Module
* OKS version - UKS Pioneer Module(orbital)
* MKS version - UKS Pioneer Module(surface)  
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 2; Workspace 1; Living space: 0
* Data 500; Science 500; Data/Science Conversion: 5:1

The Pioneer Module is the first that players will generally unlock. It's designed to be a bootstrap module, providing the very basics in base/station survivability. The Pioneer Module contains the same functionality as the stock science laboratory, and includes a greenhouse converter with a 50% economic conversion rate from `Mulch` to `Supplies` (internalizing the `Organics` step) allowing it to double the duration of any provided `Supplies`. It offers some basic storage including a large capacity battery and has a command module that allows it to function even when unmanned. MKS and OKS versions are functionally identical.

**Usage:** This part is generally used as a very first part to a base along with some form of power generation to provide basic life support recycling. The Pioneer module has the least effective life support recycling efficiency and as such it is usually best to quickly add an Aeroponics module and a Kerbitat module to stations, as these modules can provide a much more efficient means to recycle life support resources making them last longer. Once the life support recycling functions of the Pioneer module have be taken over by better modules, this part serves as replacement for a stock science lab and is the most common usage of this part.

---
## <a name="pdu">Power Distribution Unit (aka PDU)
* OKS version - OKS Power Distribution Unit
* MKS version - UKS Power Distribution Unit
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 6 Nuclear Power
* Capacity: 2; Workspace 1; Living space: 0

The Power Distribution Unit (PDU) is typically the 2nd module players will unlock. It's an efficient nuclear reactor that must be staffed for higher power generation rates. The PDU includes a PDU converter with a 66% economic conversion rate from `EnrichedUranium` to `DepletedUranium`. It offers some basic storage including a large capacity battery and has a command module that allows it to function even when unmanned. MKS and OKS versions are functionally identical.

**Usage:** The PDU is one of the most important MKS parts on any base. PDU's are the best way to power any UKS base as they have a large built battery to store EC and can produce massive amounts of EC generation. Once UKS bases start to grow beyond a few modules solar panels and other options will have a tough time keeping up with the power draw of parts, making the PDU essential.

---

## <a name="habitation">OKS Habitation Ring
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 10; Workspace 0; Living space: 10

The Habitation Ring is the only way currently to create living space on your orbital bases which contributes to Kerbal happiness, and therefore workload efficiency. Further, it provides an efficiency boost to the [OKS Kerbitat Module](#kerbitat). The OKS Habitation Ring can also be occupied and increases the capacity of the vessel, but this is not recommended at all. Any Kerbals stationed inside the Hab Ring will no longer provide a benefit to the any Modules. Kerbals inside Hab rings basically just use resources without helping to produce more. Modules must be inflated for living space to be recognized for workload efficiency.

**Usage:** The OKS Hab Ring really only used as a part to boost the efficiency of the Kerbitat module so that it can keep up with the Life Support production required by more than 2 Kerbals on an orbital base. Each Hab Ring provides support for 10 kerbals, but at some point the population of Kerbals on an OKS station can reach a point of diminishing returns.

---
## <a name="workspace">Workspace Modules
Workspace Modules are designed to create workspace in your vessel faster/cheaper than adding modules that contain converters. This will help boost workload efficiency but modules must be inflated to be recognized. Inflatable Workspace Modules also vary from MKS to OKS. MKS Workspace Module has fewer workspaces, but does have capacity for one Kerbal. MKS Workspace Modules are intended to be bolted to the top of a standard MK-II Module.

### OKS Inflatable Workspace Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 0; Workspace 4; Living space: 0

OKS Inflatable Workspaces are designed to directly boost the workload efficiency of the [[MK-III Fabricator|MK III – Refining and Manufacturing#fabrication]] and [[MK-III Refinery|MK III – Refining and Manufacturing#refinery]].  Module must be inflated for workspace to be recognized for workload efficiency.

**Usage:** Similar to the OKS Hab Ring, the workspace module helps to boost production, except it only applies to MK-III modules. This will allow the MK-III's to work and produce materials at a faster rate, but be aware they will consume resources at a faster rate as well.

### MKS Workspace Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 1; Workspace 2; Living space: 0

---
## <a name="aeroponics">Aeroponics Module
* OKS version - UKS Aeroponics Module(orbital)
* MKS version - UKS Aeroponics Module(surface)
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 2; Workspace 1; Living space: 0

An Aeroponics Module combined with a [Kerbitat](#kerbitat) make up the advanced life support system and are intended to take over from the Pioneer Module in late game. The module includes a greenhouse converter with a 90% economic conversion rate from `Mulch` to `Organics`. It also includes a cultivator which can convert `Water` and `Substrate` into `Organics`, providing means for a self sustaing life support system using in-situ resource extraction. It offers some basic storage including a large capacity battery. MKS and OKS versions are functionally identical. Aeroponics Modules get a direct workload efficiency boost from Inflatable Agricultural Modules. The MKS Aeroponics Module gets a boost of 200% from the [[MK-V Inflatable Agricultural Module|MK-V – Exploration#MKV_AgModule]] and the OKS Aeroponics Module gets a boost of 500% from the [OKS Agricultural Module](#agricultural). This boost allows the unit to function efficiently even when unstaffed.

If you have USI Life Support installed the Aeroponics Modules can get another boost of 400% from the Nom-O-Matic 25000.

**Usage:** The Aeroponics Module is used to produce `Organics` and intermediate resource in the life support chain. This part is used to replace of the Pioneer module in the life support recycling chain when coupled with the Kerbitat. When used with a Kerbitat it has much better return on recycling life support resources allowing your supplies to last much longer than they would with just a Pioneer Module. 

The Aeroponics is also the first step in producing new life support resources from raw materials. While the Aeroponics Module's converters will work without a Kerbitat module present, the processes will never complete themselves without a Kerbitat. **For this part to provide any benefit a Kerbitat Module is also required to process the `Organics` the Aeroponics Module produces. Once you have an Aeroponics unit present it is recommended to no longer use the Pioneer Module's Greenhouse converter anymore.**

---

## <a name="kerbitat">Kerbitat Module
* OKS version - UKS Kerbitat(tm)(orbital)
* MKS version - UKS Kerbitat(tm)(surface)
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 2; Workspace 1; Living space: 0

A Kerbitat Module combined with an [Agricultural Module](#agricultural) make up the advanced life support system and are intended to take over from the Pioneer Module in late game. The module includes a habitat converter with a 100% economic conversion rate from `Organics` to `Supplies`, providing a 90% economic conversion rate from `Mulch` to `Supplies`. It offers some basic storage including a large capacity battery. MKS and OKS versions are functionally identical. Kerbitat Modules get a direct workload efficiency boost from Inflatable Habitation Modules. The MKS Kerbitat Module gets a boost of 200% from the [[MK-V Inflatable Habitation Module|MK-V – Exploration#MKV_HabModule]] and the OKS Kerbitat Module gets a boost of 500% from the [OKS Habitation Ring](#habitation). This boost allows the unit to function efficiently even when unstaffed.

**Usage:** The Kerbitat is the final part in the MK-II Life Support loop. This part refines Organics into new life support resources for both USI LS and TAC LS. This module will complete the recycling of Life Support resources that is started by the Aeroponics Module, and when coupled with one they are the most efficient way to extend your life support without raw materials to make more. 

The Kerbitat also completes the process of making new life support resources from raw materials that begins with the Aeroponics unit. The Cultivator of the Kerbitat will function without an Aeroponics unit present if you were to constantly send more and more `Organics` from kerbin, but your life support waste will no longer be recycled. **A Kerbitat should always be used in conjuction with an Aeroponics Module, otherwise you no longer have a life support recycling loop.**

---
## <a name="agricultural">OKS Agricultural Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

Agricultural Modules are designed to directly boost the workload efficiency of the [OKS Aeroponics Module](#aeroponics) when inflated.

**Usage:**  The OKS Ag Module is  used as a part to boost the efficiency of the Aeroponics module so that it can keep up with the Life Support production required by more than 2 Kerbals on an orbital base. Each Ag Module provides support for 5 Kerbals, but at some point the population of Kerbals on an OKS station can reach a point of diminishing returns.


