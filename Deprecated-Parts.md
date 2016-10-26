Over time, RoverDude changes and replaces parts.  This page captures parts that are no longer supported in the latest version of MKS.
Major systems that have been removed include:  
* [UKS MK-II](#mk-ii)  
* [UKS MK-III](#mk-iii)  
* [MK-V MiniRover](#mk-v)

## The following items were deprecated as of MKS 0.50
#<a name="mk-ii"> UKS MK-II Modules (Life Support)
_This is updated for [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.40.4_

* [Overview](#overview)
* [Pioneer Module](#pioneer)
* [Power Distribution Unit](#pdu)
* [Habitation Ring](#habitation)
* [Workspace Module](#workspace)
* [Aeroponics Module](#aeroponics)
* [Kerbitat](#kerbitat)
* [Agricultural Module](#agricultural)

![](http://i.imgur.com/Kaqdflj.png)

## <a name="overview">Overview
UKS MK-II modules are the starting point for new orbiting and ground stations. These are 2.5m parts and most modules have a ground design (Modular Kolony System or MKS) and an orbital design (Orbital Kolony System or OKS). MK-II modules are focused on general life support and are necessary first steps before moving on to MK-III modules which are focused on resource processing and manufacturing. Parts will unlock at different points whether you are playing with the stock tech tree or are using the Community Tech Tree and are noted with each component. This guide assumes [Community Tech Tree 2.4](http://forum.kerbalspaceprogram.com/threads/100385).

Players should review [[Workload Efficiency and Load of UKS Modules|Efficiency and Load]] to understand how converters operate in UKS, as well as [[Life Support|Life Support]] to understand how Kerbal life support functions.

---
## <a name="pioneer">Pioneer Module
* Stock unlock: Tier 4 _Advanced Construction_; CTT unlock: Tier 8 _Long Term Habitation_
* Crew Capacity 2

The Pioneer Module is the first that players will generally unlock. It's designed to be a bootstrap module, providing the very basics in base/station survivability. The Pioneer Module can store science experiments and includes a life support recycler with a 75% efficiency for up to 5 Kerbals, allowing it to quadruple the duration of any provided `Supplies`. It has an onboard battery and a command module that allows it to function even when unmanned. MKS and OKS versions are functionally identical.

**Habitat**

Attribute       | Value 
----------------|-------------
Kerbal-Months   | 2      
Crew Affected   | 10          
Hab Multiplier  | 0           

**Life Support Recycler**

Attribute       | Value 
----------------|-------------
Crew Supported  | 5      
Recycle %       | 75          
EC Consumption  | 1    

**Storage**

Resource           | Default Qty | Max Qty
-------------------|-------------|------------
Electric Charge    | 1,000       | 1,000
Replacement Parts  | 200         | 200

---
## <a name="pdu">Power Distribution Unit
* Stock unlock: Tier 5 _Specialized Construction_; CTT unlock: Tier 6 _Nuclear Power_
* Crew Capacity 2

The Power Distribution Unit (PDU) is amongst the 2nd set of modules players will unlock. It functions as a Nuclear Power Plant, and as a Power Distributor and Coupler to and from any base part within 2 kilometers.  Its efficient nuclear reactor can be staffed for higher power generation rates, and works by converting `EnrichedUranium` to `DepletedFuel` at 67% efficiency, yielding the remainder as Xenon Gas. It offers some basic storage including a large capacity battery and has a command module that allows it to function even when unmanned. There is only an MKS version at this time.

**PDU Converter Production** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  |             | 30
EnrichedUranium | 0.00000012  |
DepletedFuel    |             | 0.00000008
XenonGas        |             | 0.00000004

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 15,000      | 15,000
EnrichedUranium | 50          | 50
DepletedFuel    | 0           | 50
XenonGas        | 0           | 50

---
## <a name="habitation">OKS Habitation Ring
* Stock unlock: Tier 4 _Advanced Construction_; CTT unlock: Tier 8 _Long Term Habitation_
* Crew Capacity 10; Workspace 0; Living space: 10

The Habitation Ring is an effective way to create living space on your orbital bases which contributes to Kerbal happiness, and therefore workload efficiency. Further, it provides an efficiency boost to the [OKS Kerbitat Module](#kerbitat). The OKS Habitation Ring can also be occupied and increases the capacity of the vessel. Modules must be inflated for living space to be recognized for workload efficiency. There is no surface version.

**Habitat**

Attribute       | Value 
----------------|-------------
Kerbal-Months   | 6.25      
Crew Affected   | 10          
Hab Multiplier  | 0           

**Life Support Recycler**

Attribute       | Value 
----------------|-------------
Crew Supported  | 5      
Recycle %       | 25          
EC Consumption  | 1    

---
## <a name="workspace">Workspace Module

### OKS Inflatable Workspace
* Stock unlock: Tier 4 _Advanced Construction_; CTT unlock: Tier 8 Long Term Habitation
* Crew Capacity 2 (when inflated); Workspace 4; Living space: 0

A heavier Workspace for your orbital stations.

### MKS Workspace Module
* Stock unlock: Tier 4 _Advanced Construction_; CTT unlock: Tier 8 Long Term Habitation
* Crew Capacity 1; Workspace 2; Living space: 0

Workspace Modules are designed to create workspace in your vessel faster/cheaper than adding modules that contain converters; this will help boost workload efficiency.  MKS Workspace Modules have fewer workspaces, but do have capacity for one Kerbal. MKS Workspace Modules are intended to be bolted to the top of a standard MK-II Module.

Resource           | Default Qty | Max Qty
-------------------|-------------|------------
Electric Charge    | 1,000       | 1,000
Replacement Parts  | 200         | 200
Material Kits      | 0           | 200
Machinery          | 200         | 200
Specialized Parts  | 0           | 200

---
## <a name="aeroponics">Aeroponics Module
* Stock unlock: Tier 5 _Specialized Construction_; CTT unlock: Tier 8 _Long Term Habitation_
* Crew Capacity 2; Workspace 1; Living Space 0
* Synergy: [[MK-V Inflatable Agricultural Module|Parts:-MK-V#MKV_AgModule]] (200% for MKS)
* Synergy: [OKS Agricultural Module](#agricultural) (500% for OKS) 
* Synergy: USI-LS Nom-O-Matic 25000 (400%)

The Aeroponics Module combined with a [Kerbitat](#kerbitat) make up the advanced life support system and are intended to take over from the Pioneer Module in late game. The module includes a Life Support Recycler, Habitation Space, and Supplies Cultivator.  This Cultivator provides a means for a closed-loop life support system using in-situe resource extraction. 
Aeroponics Modules get a direct workload efficiency boost from Inflatable Agricultural Modules. The MKS Aeroponics Module gets a boost of 200% from the [[MK-V Inflatable Agricultural Module|Parts:-MK-V#MKV_AgModule]] and the OKS Aeroponics Module gets a boost of 500% from the [OKS Agricultural Module](#agricultural). This boost allows the unit to function efficiently even when unstaffed.

There are MKS and OKS versions, which are functionally identical with the exception of their synergy bonuses.

**Habitat**

Attribute       | Value 
----------------|-------------
Kerbal-Months   | 2      
Crew Affected   | 10          
Hab Multiplier  | 1.25           

**Life Support Recycler**

Attribute       | Value 
----------------|-------------
Crew Supported  | 5      
Recycle %       | 50         
EC Consumption  | 1    

**Cultivator** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Water          | 0.005       |
Substrate      | 0.005       |
Fertilizer     | 0.000025    | 
Supplies       |             | 0.00250
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource       | Default Qty | Max Qty
---------------|-------------|------------
ElectricCharge | 10,000      | 10,000
Machinery      | 200         | 2,000
Recyclables    | 0           | 2,000
ReplacementParts|200         | 200

---
## <a name="kerbitat">Kerbitat Module
* Stock unlock: Tier 5 _Specialized Construction_; CTT unlock: Tier 8 _Long Term Habitation_
* Capacity: 2

A Kerbitat Module combined with an [Agricultural Module](#agricultural) make up the advanced life support system and are intended to take over from the Pioneer Module in late game. Both OKS and MKS versions include a Life Support Recycler and Habitation Space.  The Recycler is of note because it uses water to extend supplies ten-fold.

**Habitat**

Attribute       | Value 
----------------|-------------
Kerbal-Months   | 2      
Crew Affected   | 10          
Hab Multiplier  | 3          

**Life Support Recycler**

Attribute       | Value 
----------------|-------------
Crew Supported  | 5      
Recycle %       | 90         
EC Consumption  | 1 
Water Consumption| 0.005   

**Storage**

Resource       | Default Qty | Max Qty
---------------|-------------|------------
ElectricCharge | 1000        | 1000
ReplacementParts|200         | 200

---
## <a name="agricultural">OKS Agricultural Module
* Stock unlock: Tier 4 _Advanced Construction_; CTT unlock: Tier 8 _Long Term Habitation_
* Crew Capacity 0; Workspace 2; Living space: 0
* Primary Crew: Scientist
* Secondary Crew: Engineer

The OKS Agricultural Module is designed to convert Kerbal waste Mulch with Fertilizer at an 8:1 ratio to make 9 units of Supplies.  Because of it's utility, this uses up much more machinery than other processes.  This also gets a bonus from Scientists and Engineers.

**Life Support Recycler**

Attribute       | Value 
----------------|-------------
Crew Supported  | 5      
Recycle %       | 25         
EC Consumption  | 1    

**Agroponics**

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 6           |
Mulch          | 0.004       |
Fertilizer     | 0.0005      | 
Supplies       |             | 0.0045
Machinery      | 0.00002     |
Recyclables    |             | 0.00002
400 `Machinery` required for full operation

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
Supplies        | 0           | 1,000
Fertilizer      | 0           | 1,000
Mulch           | 0           | 1,000
Machinery       | 400         | 400
ReplacementParts| 400         | 400

### UKS Orbital Workshop
* Stock unlock: Tier 5 _Specialized Construction_; CTT unlock: Tier 8 _Long Term Habitation_
* Crew Capacity: 2

The UKS Orbital Workshop serves to make Machinery (from Metals, Chemicals, Polymers and Specialized Parts) and Material Kits (from Metals, Chemicals, and Polymers). The latter operation slowly consumes Machinery, and both must have 200 Machinery on hand.

**Machinery**

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 3           | 
Metals          | 0.3         |
Chemicals       | 0.3         | 
Polymers        | 0.3         | 
SpecializedParts| 0.1         | 
Machinery       |             | 1

**Material Kits**

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 3           | 
Metals          | 0.25        |
Chemicals       | 0.25        | 
Polymers        | 0.25        | 
Material Kits   |             | 2.84
Machinery       | 0.00001     | 
Recyclabes      |             | 0.00001

**Storage**

Resource           | Default Qty | Max Qty
-------------------|-------------|------------
Electric Charge    | 1,000       | 1,000
Replacement Parts  | 200         | 200
Material Kits      | 0           | 200
Machinery          | 200         | 200
Specialized Parts  | 0           | 200


***
#<a name="mk-iii"> UKS MK-III Modules (Refining and Manufacturing)
_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.40.4_


* [Overview](#overview)
* [Training Akademy](#akademy)
* [Industrial Regolith Sifter](#sifter)
* [Mobile Refinery](#refinery)
* [Fabrication Module](#fabrication)
* [Nuclear Fuel Processor](#nuclear)
* [Octagonal Landing Module](#lander)
* [Fuel Refinery/Legacy](#fuel)

![](http://i.imgur.com/zerEWkQ.png)

## <a name="overview">Overview
UKS MK-III parts are 3.75m parts, and the same part is used for both orbital stations and ground colonies. MK-III modules are generally focused on resource processing and manufacturing and are typically late-game parts. Parts will unlock at different points whether you are playing with the stock tech tree or are using the Community Tech Tree and are noted with each component. This guide assumes [Community Tech Tree 2.4](http://forum.kerbalspaceprogram.com/threads/100385).

Players should review [[Workload Efficiency and Load of UKS Modules|Efficiency and Load]] to understand how converters operate in UKS, as well as [[Life Support|Life Support]] to understand how Kerbal life support functions, and the [[MK II - Life Support|Parts:-MK-II]] pages.

---
## <a name="akademy">UKS Training Akademy
* Stock unlock: Tier 5 Advanced Exploration; CTT unlock: Tier 5 Advanced Exploration
* Capacity: 12; Workspace 5; Living space: 0
* Science: 1500; Data 1500; Data/Science Conversion: 5:1

The Training Akademy isn't focused on refining or manufacturing, but on the training of Kerbals. The most experienced Kerbal will share his/her specific experience (excluding flag planting) with the other Kerbals housed in the Akademy. Experience transfer is class-specific - the most experienced pilot will only train up other pilots, etc. Trainees can be trained to one level below the most senior Kerbal, to a maximum of one star if the Akademy is located on Kerbin, two stars if located in orbit, and three stars if located on the surface of another body. Trainees receive the experience on-site and don't need to return to Kerbin.

The Akademy also contains a high capacity science lab. It holds 3 times as much data as the stock science lab at 1500 data and science.

---
## <a name="sifter">Industrial Regolith Sifter
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Off-World Robotics
* Capacity: 4; Workspace 5; Living space: 0; EPL Productivity Factor: 5

The Industrial Regolith Sifter can take Dirt and extract small quantities of all resources found on a planet. It can also create Fertilizer from Gypsum or Minerals, and Water from Hydrates. 

The Regolith Sifter gets a 100% workload efficiency boost from each of MK-V Smelter, MK-V Sifter, Mk-V Crusher, and Orbital Inflatable Workspace.

Can store 6500L of parts if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Mineral Fertilizer Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Minerals       | 2.5         |
Fertilizer     |             | 0.25
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Gypsum Fertilizer Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Gypsum         | 2.5         |
Fertilizer     |             | 0.25
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**H2O Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Hydrates       | 2.5         |
Water          |             | 0.25
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Dirt Sifter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Dirt           | 2.5         |
Resources      |             | ???
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 10,000      | 10,000
Machinery       | 200         | 2,000
Recyclables     | 0           | 2,000
Dirt            | 0           | 2,000


---
## <a name="refinery">Mobile Refinery
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Off-World Robotics
* Capacity: 4; Workspace 5; Living space: 0; EPL Productivity Factor: 5

The Mobile Refinery has Convers that will change `Substrate` to `Polymers`; `MetallicOre` to `Metals` and `Minerals` to `Chemicals` at 10% efficiency. `Polymers`, `Metals`, and `Chemicals` are currently only used by the [[OKS Inflatable Workspace|Parts:-Mk-II#workspace]] and the orbital workshop to produce `MaterialKits`. Alone they are of moderate value and can be sold profitably at KSC with an efficient off-world fuel refining operation. 

The MK-III gets a 100% workload efficiency boost from each of MK-V Smelter, MK-V Sifter, and Orbital Inflatable Workspaces.

Can store 6500L of parts if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.


**Metals Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
MetallicOre    | 2.5         |
Metals         |             | 0.25
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Chemicals Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Minerals       | 2.5         |
Chemicals      |             | 0.25
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Polymers Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Substrate      | 2.5         |
Polymers       |             | 0.25
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 10,000      | 10,000
Machinery       | 200         | 2,000
Recyclables     | 0           | 2,000

---
## <a name="fabrication">Fabrication Module
* Stock unlock: Tier 6 Advanced MetalWorks; CTT unlock: Tier 9 Orbital Assembly
* Capacity: 4; Workspace 5; Living space: 0; EPL Productivity Factor: 5

The Fabrication Module has two converters. The first converter (Specialized Parts)converts equal quantities of `Exotic Minerals` and `Rare Metals`, into `Specialized Parts`. `Specialized Parts` are needed by the workshop to manufacture `Machinery`. The second converter (Recycler) converts `Recyclables` into 30% each of `Metals`, `Chemicals`, and `Polymers`, and 10% `Specialized Parts`. Combined with the engineer's ability to scrap vessel components and turn them into `Recyclables` this provides a means to recycle produced materials efficiently. 

Fabricators get a direct workload efficiency boost from Inflatable Workspaces and Workshops. The MK-III Fabricator gets a boost of 100% from the [[MK-V Inflatable Workshop|Parts:-Mk-V#MKV_Workshop]] and also gets a boost of 100% from the [[OKS Inflatable Workspace|Parts:-MK-II#workspace]]. This boost allows the unit to function efficiently even when unstaffed.

Can store 6500L of parts if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Recycler Converter Production** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 12          |
Recycleables    | 1.0         | 
Chemicals       |             | 0.3
Polymers        |             | 0.3
Specilized Parts|             | 0.3
Metals          |             | 0.1
Machinery       | 0.000001    | 
Recyclables     |             | 0.000001
2000 `Machinery` required for full operation

**Specialized Parts Converter Production** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 12          |
Rare Metals     | 0.5         | 
Exotic Metals   | 0.5         | 
SpecializedParts|             | 1.0
Machinery       | 0.000001    | 
Recyclables     |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 10,000      | 10,000
Machinery       | 200         | 2,000
Recyclables     | 0           | 2,000

---
## <a name="nuclear">Nuclear Fuel Processor
* Stock unlock: Tier 5 Specialized Construction; CTT unlock:
* Capacity: 4; Workspace 5; Living space: 0; EPL Productivity Factor: 5

The nuclear fuel processor has two converters onboard: a Centrifuge and a Breeder.  The Centrifuge converts `Uraninite` which can be mined on planets and moons to `EnrichedUranium` which is used to power nuclear reactors.  The breeder converts `DepletedFuel` to `EnrichedUranium` to be used once again by nuclear reactors.  The converters require at least 1 scientist (full benefit) or engineer (at a reduced benefit) to function.

**Centrifuge Converter** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 6           |
Uraninite       | 1           | 
EnrichedUranium |             | 0.00085
Machinery       | 0.000001    | 
Recyclables     |             | 0.000001
2000 `Machinery` required for full operation

**Breeder Converter** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 18          |
DepletedFuel    | 0.0017      | 
EnrichedUranium |             | 0.000425
Machinery       | 0.000001    | 
Recyclables     |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 10,000      | 10,000
EnrichedUranium | 0           | 500
Depleted Fuel   | 0           | 500
Machinery       | 200         | 2,000
Recyclables     | 0           | 2,000
---
## <a name="lander">Octagonal Landing Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

The Octagonal Landing Module is designed to accompany the MK-III modules as an end-cap. This module combines a switchable cargo hold, deployable landing gear, and an RCS system to help with landing.

Can store parts if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
MetallicOre     | 0           | 750
Substrate       | 0           | 750
Minerals        | 0           | 750
Water           | 0           | 750
                |             |
Chemicals       | 0           | 750
Polymers        | 0           | 750
Metals          | 0           | 750
                |             |
Machinery       | 0           | 1,000
Recyclables     | 0           | 1,000
RocketParts     | 0           | 200
                |             |
LiquidFuel      | 1,350       | 1,350
Oxidizer        | 1,650       | 1,650
                |             |
MonoPropellant  | 3,000       | 3,000
                |             |
Supplies        | 1,000       | 1,000
Mulch           | 0           | 1,000
Organics        | 0           | 1,000


---
##<a name="fuel">Fuel Refinery (Legacy)
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Off-World Robotics
* Capacity: 4; Workspace 5; Living space: 0

This module was been marked as a legacy component in update 0.33.2.  This entry will remain for those players that have not updated, but all new players should forgo its use.
The Fuel Refinery has three converters for turning `Water` into both `LiquidFuel` and `Oxidizer`, `Water` into `MonoPropellant`, and `Water` into `LqdHydrogen`. In addition, it contains a converter for turning `Uraninite` into `EnrichedUranium`, and a converter for reprocessing `DepletedUranium` into `EnrichedUranium`. A Pioneer Module will be needed for an engineer to be able to transfer the radioactive materials from the Power Distribution Unit to the Fuel Refinery. Some players will build the Fuel Refinery ahead of the Refinery + Fabricator combination in a surface colony to allow for vessels to deliver greater payloads and refuel for a return trip. 

Fuel Refineries get a direct workload efficiency boost from Comm-Labs. The MK-III Fuel Refinery gets a boost of 100% from the [[MK-V Comm-Lab|Parts:-Mk-V#MKV_CommPak]].

Can store parts if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

![Fuel Refining](https://www.dropbox.com/s/ihqsd9oi4saeuf5/Prod_FuelRefinery.png?dl=1)

**LFO Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Water          | 15          |
LiquidFuel     |             | 0.9
Oxidizer       |             | 1.1
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**MonoProp Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Water          | 15          |
MonoPropellant |             | 2
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**LH2 Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Water          | 15          |
LqdHydrogen    |             | 10
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Centrifuge Converter Production** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 6           |
Uraninite       | 0.00085     | 
EnrichedUranium |             | 0.00085
Machinery       | 0.000001    |
Recyclables     |             | 0.000001
2000 `Machinery` required for full operation

**Breeder Converter Production** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 18          |
DepletedUranium | 0.00085     | 
EnrichedUranium |             | 0.000425
Machinery       | 0.000001    |
Recyclables     |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 10,000      | 10,000
Machinery       | 200         | 2,000
EnrichedUranium | 0           | 1,000
DepletedUranium | 0           | 1,000


***

## The following part was deprecated as of UKS version 0.40.4

## <a name="mk-v"> MK V Parts

---
### <a name="MiniRover">MK-V Logistics Rover
* Stock unlock: Tier 4 Advanced Construction
* Capacity: 1; Workspace 0; Living space: 0

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
ElectricCharge   | 500         | 500
Supplies         | 0           | 150
Mulch            | 0           | 150