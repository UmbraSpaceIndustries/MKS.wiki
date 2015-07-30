# UKS MK-III Modules (Refining and Manufacturing)
_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_

* [Overview](#overview)
* [Training Akademy](#akademy)
* [Fuel Refinery](#fuel)
* [Mobile Refinery](#refinery)
* [Fabrication Module](#fabrication)
* [Octagonal Landing Module](#lander)

## <a name="overview">Overview
UKS MK-III modules are the starting point for new orbiting and ground stations. These are 3.75m parts, same part used for both orbital stations and ground colonies. MK-III modules are generally focused on resource processing and manufacturing and are typically late-game parts. Parts will unlock at different points whether you are playing with the stock tech tree or are using the Community Tech Tree and are noted with each component. This guide assumes [Community Tech Tree 2.1](http://forum.kerbalspaceprogram.com/threads/100385).

Players should review [[Workload Efficiency and Load of UKS Modules|Efficiency and Load]] to understand how converters operate in UKS, as well as [[Life Support|Life Support]] to understand how Kerbal life support functions, and the [[MK II - Life Support|MK II – Life Support]] pages.

---
## <a name="akademy">Training Akademy
* Stock unlock: Tier 5 Advanced Exploration; CTT unlock: Tier 5 Advanced Exploration
* Capacity: 12; Workspace 5; Living space: 0
* Science: 1500; Data 1500; Data/Science Conversion: 5:1

The Training Akademy isn't focused on refining or manufacturing but on training of Kerbals. The most experienced Kerbal will share his/her specific experience (excluding flag planting) with the other Kerbals housed in the Akademy. Experience transfer is class-specific - the most experienced pilot will only train up other pilots, etc. Trainees cannot be trained higher than the level below that of the most senior Kerbal, and can not be trained higher than one star if the Akademy is located on Kerbin, two stars if located in orbit, and three stars if located on the surface of another body. Trainees receive the experience on-site and don't need to return to Kerbin.

The Akademy also contains a high capacity science lab. It holds 3x as much data and science as a Mobile Processing Lab but requires two crew and processes at the same rate.

---
##<a name="fuel">Fuel Refinery
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 9 Offworld Manufacturing
* Capacity: 4; Workspace 5; Living space: 0

The Fuel Refinery has three converters for turning `Water` into both `LiquidFuel` and `Oxidizer`, `Water` into `MonoPropellant`, and `Water` into `LqdHydrogen`. In addition, it contains a converter for turning `Uraninite` into `EnrichedUranium`, and a converter for reprocessing `DepletedUranium` into `EnrichedUranium`. A Pioneer Module will be needed for an engineer to be able to transfer the radioactive materials from the Power Distribution Unit to the Fuel Refinery. Some players will build the Fuel Refinery ahead of the Refinery + Fabricator combination in a surface colony to allow for vessels to deliver greater payloads and refuel for a return trip. 

Fuel Refinery's get a direct workload efficiency boost from Comm-Labs. The MK-III Fuel Refinery gets a boost of 100% from the [[MK-V Comm-Lab|MK V – Exploration#MKV_CommPak]].

Can store parts if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

![Fuel Production](https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_fuel_refinery.svg)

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
## <a name="refinery">Mobile Refinery
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 9 Offworld Manufacturing
* Capacity: 4; Workspace 5; Living space: 0

The Mobile Refinery has converters from `Substrate` to `Polymers`; from `MetallicOre` to `Metals` with some `RareMetals` as byproducts; and from `Minerals` to `Chemicals` with some `ExoticMinerals` as byproducts. `RareMetals` and `ExoticMinerals` currently have no productive use, but are quite valuable and can be sold by recovering their container at KSC. `Polymers`, `Metals`, and `Chemicals` are currently only used by the [Fabrication Module](#fabrication). Alone they are of moderate value and can be sold profitably at KSC with an efficient off-world fuel refining operation. 

Refinery's get a direct workload efficiency boost from Smelters, Sifters and Inflatable Workspaces. The MK-III Refinery gets a boost of 100% from the [[MK-V Smelter|MK V – Exploration#MKV_Smelter]], gets a boost of 100% from the [[MK-V Sifter|MK V – Exploration#MKV_Sifter]] and also gets a boost of 100% from the [[OKS Inflatable Workspace|MK II – Life-Support#workspace]].

Can store parts if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

![Refinery Production](https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_refinery.svg)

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
## <a name="fabrication">Fabrication Module
* Stock unlock: Tier 6 Advanced MetalWorks; CTT unlock: Tier 8 Orbital Assembly
* Capacity: 4; Workspace 5; Living space: 0

The Fabrication Module has three key converters. The most important converts equal quantities of `Polymers`, `Metals`, and `Chemicals` into `Machinery` which are consumed by most UKS converters. Without the ability to produce `Machinery `, colonies are dependent on periodic shipments from KSC. The second also converts equal quantities of `Polymers`, `Metals`, and `Chemicals` but into `RocketParts`. `RocketParts` are used by the Orbital Shipyard and Mobile Launch Platform to build vessels off-world. The third converts `Recyclables` into equal quantities of `Polymers`, `Metals`, and `Chemicals`. Combined with the engineer's ability to scrap vessel components and turn them into `Recyclables` or `SpecializedParts`, this provides a means to recycle approximately ⅔ of produced materials. 

Fabricators get a direct workload efficiency boost from Inflatable Workspaces and Workshops. The MK-III Fabricator gets a boost of 100% from the [[MK-V Inflatable Workshop|MK V – Exploration#MKV_Workshop]] and also gets a boost of 100% from the [[OKS Inflatable Workspace|MK II – Life-Support#workspace]]. This boost allows the unit to function efficiently even when unstaffed.

Can store parts if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

![Fabrication Production](https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_fabrication.svg)

**RocketParts Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Metals         | 0.25        | 
Chemicals      | 0.25        | 
Polymers       | 0.25        |
RocketParts    |             | 0.75
Machinery      | 0.000001    | 
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Machinery Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Metals         | 0.25        | 
Chemicals      | 0.25        | 
Polymers       | 0.25        |
Machinery      | 0.000001    | 0.75
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Recycler Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Recyclables    | 1           | 0.000001
Metals         |             | 0.25 
Chemicals      |             | 0.25
Polymers       |             | 0.25
Machinery      | 0.000001    | 
2000 `Machinery` required for full operation

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 10,000      | 10,000
Machinery       | 200         | 2,000
Recyclables     | 0           | 2,000

---
## <a name="lander">Octagonal Landing Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

The Octagonal Landing Module is designed to be accompanied with the MK-III modules. This module combines a service compartment to store resources, along with a deployable landing gear and a RCS system to help with landing.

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