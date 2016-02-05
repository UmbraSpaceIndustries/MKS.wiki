# UKS MK-III Modules (Refining and Manufacturing)
_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_

* [Overview](#overview)
* [Training Akademy](#akademy)
* [Fuel Refinery](#fuel)
* [Mobile Refinery](#refinery)
* [Fabrication Module](#fabrication)
* [Nuclear Fuel Processor](#nuclear)
* [Octagonal Landing Module](#lander)

## <a name="overview">Overview
Please note, this wiki page is currently in the process of being updated.  The parts that are outdated are marked as well as the parts that have been updated.  UKS MK-III parts are 3.75m parts, same part used for both orbital stations and ground colonies. MK-III modules are generally focused on resource processing and manufacturing and are typically late-game parts. Parts will unlock at different points whether you are playing with the stock tech tree or are using the Community Tech Tree and are noted with each component. This guide assumes [Community Tech Tree 2.1](http://forum.kerbalspaceprogram.com/threads/100385).

Players should review [[Workload Efficiency and Load of UKS Modules|Efficiency and Load]] to understand how converters operate in UKS, as well as [[Life Support|Life Support]] to understand how Kerbal life support functions, and the [[MK II - Life Support|MK II – Life Support]] pages.

---
## <a name="akademy">Training Akademy (Updated for 0.33.4)
* Stock unlock: Tier 5 Advanced Exploration; CTT unlock: Tier 5 Advanced Exploration
* Capacity: 12; Workspace 5; Living space: 0
* Science: 1500; Data 1500; Data/Science Conversion: 5:1

The Training Akademy isn't focused on refining or manufacturing, but on the training of Kerbals. The most experienced Kerbal will share his/her specific experience (excluding flag planting) with the other Kerbals housed in the Akademy. Experience transfer is class-specific - the most experienced pilot will only train up other pilots, etc. Trainees cannot be trained higher than the level below that of the most senior Kerbal, and can not be trained higher than one star if the Akademy is located on Kerbin, two stars if located in orbit, and three stars if located on the surface of another body. Trainees receive the experience on-site and don't need to return to Kerbin.

The Akademy also contains a high capacity science lab. It holds 3 times as much data as the stock science lab at 1500 data and science.

---
##<a name="fuel">Fuel Refinery (Legacy)
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Off-World Robotics
* Capacity: 4; Workspace 5; Living space: 0

This module was been marked as a legacy component in update 0.33.2.  This entry will remain for those that has not updated. 
The Fuel Refinery has three converters for turning `Water` into both `LiquidFuel` and `Oxidizer`, `Water` into `MonoPropellant`, and `Water` into `LqdHydrogen`. In addition, it contains a converter for turning `Uraninite` into `EnrichedUranium`, and a converter for reprocessing `DepletedUranium` into `EnrichedUranium`. A Pioneer Module will be needed for an engineer to be able to transfer the radioactive materials from the Power Distribution Unit to the Fuel Refinery. Some players will build the Fuel Refinery ahead of the Refinery + Fabricator combination in a surface colony to allow for vessels to deliver greater payloads and refuel for a return trip. 

Fuel Refineries get a direct workload efficiency boost from Comm-Labs. The MK-III Fuel Refinery gets a boost of 100% from the [[MK-V Comm-Lab|MK V – Exploration#MKV_CommPak]].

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

---
## <a name="refinery">Mobile Refinery (Updated for 0.33.4)
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Off-World Robotics
* Capacity: 4; Workspace 5; Living space: 0; EPL Productivity Factor: 5

The Mobile Refinery has converters from `Substrate` to `Polymers`; from `MetallicOre` to `Metals` and from `Minerals` to `Chemicals`. `Polymers`, `Metals`, and `Chemicals` are currently only used by the [[OKS Inflatable Workspace|MK II – Life-Support#workspace]] and the orbital workshop to produce `MaterialKits`. Alone they are of moderate value and can be sold profitably at KSC with an efficient off-world fuel refining operation. 

The MK-III gets a 100% workload efficiency boost from each of MK-V SmelterSmelters, Sifters, and MK-V Inflatable Workspaces (including the Orbital Workshop.

Can store 6500L of parts if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.


**Metals Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
MetallicOre    | 2.5         |
Metals         |             | 0.25
RareMetals     |             | 0.00025
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Chemicals Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Minerals       | 2.5         |
Chemicals      |             | 0.25
ExoticMinerals |             | 0.00025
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
## <a name="fabrication">Fabrication Module (Updated for 0.33.4)
* Stock unlock: Tier 6 Advanced MetalWorks; CTT unlock: Tier 9 Orbital Assembly
* Capacity: 4; Workspace 5; Living space: 0; EPL Productivity Factor: 5

The Fabrication Module has two converters. The first converter (Specialized Parts)converts equal quantities of `Exotic Minerals` and `Rare Metals`, into `Specialized Parts`. `Specialized Parts` are needed by the workshop to manufacture `Material Kits`and `Machinery`. The second converter (Recycler) converts `Recyclables` into equal quantities of `Metals`, `Chemicals`, `Polymers` and `Specialized Parts`. Combined with the engineer's ability to scrap vessel components and turn them into `Recyclables`this provides a means to recycle approximately ⅔ of produced materials. 

Fabricators get a direct workload efficiency boost from Inflatable Workspaces and Workshops. The MK-III Fabricator gets a boost of 100% from the [[MK-V Inflatable Workshop|MK V – Exploration#MKV_Workshop]] and also gets a boost of 100% from the [[OKS Inflatable Workspace|MK II – Life-Support#workspace]]. This boost allows the unit to function efficiently even when unstaffed.

Can store 6500L of parts if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Recycler Converter Production** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 12          |
Recycleables    | 1.0         | 
Chemicals       |             | 0.2
Polymers        |             | 0.2
Specilized Parts|             | 0.2
Metals          |             | 0.2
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
## <a name="nuclear">Nuclear Fuel Processor (Updated for 0.33.4)
* Stock unlock: Tier 5 Specialized Construction; CTT unlock:
* Capacity: 4; Workspace 5; Living space: 0; EPL Productivity Factor: 5

The nuclear fuel processor has two converters onboard.  The first converter named Centrifuge converts `Uraninite` which can be mined on planets and moons to `EnrichedUranium` which is used to power nuclear reactors.  The second converter is the breeder.  The breeder converts `DepleatedFuel` which is used `EnrichedUranium` to `EnrichedUranium` to be used once again by nuclear reactors.  The converters require at least 1 scientist or engineer (at a reduced benefit) to function.

**Centrifuge Converter** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 6           |
Uraninite       | 0.00085     | 
EnrichedUranium |             | 0.00085
Machinery       | 0.000001    | 
Recyclables     |             | 0.000001
2000 `Machinery` required for full operation

**Breeder Converter** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 18          |
DepleatedFuel   | 0.00085     | 
EnrichedUranium |             | 0.000425
Machinery       | 0.000001    | 
Recyclables     |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 10,000      | 10,000
EnrichedUranium | 0           | 1,000
Depleated Fuel  | 0           | 1,000
Machinery       | 200         | 2,000
Recyclables     | 0           | 2,000
---
## <a name="lander">Octagonal Landing Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

The Octagonal Landing Module is designed to be accompanied with the MK-III modules. This module combines a service compartment to store resources, along with a deployable landing gear and an RCS system to help with landing.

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