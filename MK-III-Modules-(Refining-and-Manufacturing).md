#UKS MK-III Modules (Refining and Manufacturing)
_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588-1-0-2-USI-Kolonization-Systems-%28MKS-OKS%29-%280-30-2%29-2015-05-15) version 0.30.4_

* [Overview](#overview)
* [Training Akademy](#akademy)
* [Fuel Refinery](#fuel)
* [Mobile Refinery](#mobile)
* [Fabrication Module](#fabrication)

##<a name="overview">Overview
UKS MK-III modules are the starting point for new orbiting and ground stations. These are 3.75+m parts, same part used for both orbital stations and ground colonies. MK-III modules are generally focused on resource processing and manufacturing and are typically late-game parts. Parts will unlock at different points whether you are playing with the stock tech tree or are using the Community Tech Tree and are noted with each component. This guide assumes [Community Tech Tree 2.1](http://forum.kerbalspaceprogram.com/threads/100385-1-02-Community-Tech-Tree-2-1-last-updated-06-05-15).

Players should review [[Workload Efficiency and Load of UKS Modules|Efficiency and Load]] to understand how converters operate in UKS, as well as [[Life Support|Life Support]] to understand how kerbal life support functions, and the [[MK II Module|MK II Modules (Life Support)]] pages.

---
##<a name="akademy">Training Akademy
* Stock unlock: Tier 4 Space Exploration; CTT unlock: Tier 4 Space Exploration
* Capacity: 12; Workspace 5; Living space: 0
* Science: 1500; Data 1500; Data/Science Conversion: 5:1

The Training Akademy isn't focused on refining or manufacturing but on training of Kerbals. The most experienced Kerbal will share his/her specific experience (excluding flag planting) with the other Kerbals housed in the Akademy. Experience transfer is class-specific - the most experienced pilot will only train up other pilots, etc. Trainees cannot be trained higher than the level below that of the most senior Kerbal, and can not be trained higher than one star if the Akademy is located on Kerbin, two stars if located in orbit, and three stars if located on the surface of another body. Trainees receive the experience on-site and need not return to Kerbin.

Th Akademy also contains a high capacity science lab. It holds 3x as much data and science as a Mobile Processing Lab but requires two crew and processes at the same rate.

---
##<a name="fuel">Fuel Refinery
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Offworld Manufacturing
* Capacity: 4; Workspace 5; Living space: 0

Fuel Refinery has three converters for turning `Water` into both `LiquidFuel` and `Oxidizer`, `Water` into `Monopropellant`, and `Water` into `LqdHydrogen`. In addition, it contains a converter for turning `Uraninite` into `EnrichedUranium`, and a converter for reprocessing `DepletedUranium` into `EnrichedUranium`. A Pioneer Module will be needed for an engineer to be able to transfer the radioactive materials from the Power Distribution Unit to the Fuel Refinery. Some players will build the Fuel Refinery ahead of the Refinery + Fabricator combination in a surface colony to allow for vessels to deliver greater payloads and refuel for a return trip. 

As with most UKS converters, all consume `Machinery` to operate and produce a small amount of `Recyclables`.

![Fuel Production](https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_fuel_refinery.svg)

**LFO Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Water          | 5           |
LiquidFuel     |             | 0.9
Oxidizer       |             | 1.1
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
_2000 machinery required for full operation_

**Monoprop Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Water          | 5           |
Monopropellant |             | 2
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
_2000 machinery required for full operation_

**LH2 Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Water          | 5           |
LqdHydrogen    |             | 2
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
_2000 machinery required for full operation_

**Centrifuge** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 6           |
Water           | 5           |
Uraninite       | 0.00085     | 
EnrichedUranium |             | 0.00085
Machinery       | 0.000001    |
Recyclables     |             | 0.000001
_2000 machinery required for full operation_

**Breeder** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  | 18          |
Water           | 5           |
DepletedUranium | 0.00085     | 
EnrichedUranium |             | 0.000425
Machinery       | 0.000001    |
Recyclables     |             | 0.000001
_2000 machinery required for full operation_

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 10,000      | 10,000
DepletedUranium | 0           | 1000
EnrichedUranium | 0           | 1000
Machinery       | 200         | 2,000

---
##<a name="fuel">Mobile Refinery
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Offworld Manufacturing
* Capacity: 4; Workspace 5; Living space: 0

Mobile Refinery has converters from `Substrate` to `Polymers`; from `MetallicOre` to `Metals` with some `RareMetals` as byproducts; and from `Minerals` to `Chemicals` with some `ExoticMinerals` as byproducts. `RareMetals` and `ExoticMinerals` currently have no productive use, but are quite valuable and can be sold by recovering their container at KSC. `Polymers`, `Metals`, and `Chemicals` are currently only used by the [[Fabrication Module|#fabrication]]. Alone they are of moderate value and can be sold profitably at KSC with an efficient off-world fuel refining operation. 

As with most UKS converters, all consume `Machinery` to operate and produce a small amount of `Recyclables`.

![Refinery Production](https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_refinery.svg)

**Polymers** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Substrate      | 2.5         |
Polymers       |             | 0.25
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
_2000 machinery required for full operation_

**Metals** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
MetallicOre    | 2.5         |
Metals         |             | 0.25
RareMetals     |             | 0.00025
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
_2000 machinery required for full operation_

**Chemicals** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Minerals       | 2.5         |
Chemicals      |             | 0.25
ExoticMinerals |             | 0.00025
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
_2000 machinery required for full operation_

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 10,000      | 10,000
Machinery       | 200         | 2,000
Recyclables     | 0           | 2,000

---
##<a name="fabrication">Fabrication Module
* Stock unlock: Tier 6 Advanced Metalworks; CTT unlock: Tier 9 Orbital Assembly
* Capacity: 4; Workspace 5; Living space: 0

Fabrication Module has three key converters. The most important converts equal quantities of `Polymers`, `Metals`, and `Chemicals` into `Machinery` which are consumed by most UKS converters. Without the ability to produce `Machinery `, colonies are dependent on periodic shipments from KSC. The second also converts equal quantities of `Polymers`, `Metals`, and `Chemicals` but into `RocketParts`. `RocketParts` are used by the Orbital Shipyard and Mobile Launch Platform to build vessels off-world. The third converts `Recyclables` into equal quantities of `Polymers`, `Metals`, and `Chemicals`. Combined with the engineer ability to scrap vessel components and turn them into `Recyclables`, this provides a means to recycle approximately ⅔ of produced materials. 

As with most UKS converters, all consume `Machinery` to operate and produce a small amount of `Recyclables`. The Fabrication Module has very limited utility without an accompanying [[Mobile Refinery|#mobile]].

![Fabrication Production](https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_fabrication.svg)

**Machinery** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Polymers       | 0.25        |
Metals         | 0.25        | 
Chemicals      | 0.25        | 
Machinery      | 0.000001    | 0.75
Recyclables    |             | 0.000001
_2000 machinery required for full operation_

**Rocket Parts** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 18          |
Polymers       | 0.25        |
Metals         | 0.25        | 
Chemicals      | 0.25        | 
RocketParts    |             | 0.75
Machinery      | 0.000001    | 
Recyclables    |             | 0.000001
_2000 machinery required for full operation_

**Recycler** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Recyclables    | 1           | 0.000001
Polymers       |             | 0.25
Metals         |             | 0.25 
Chemicals      |             | 0.25
Machinery      | 0.000001    | 
_2000 machinery required for full operation_

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 10,000      | 10,000
Machinery       | 200         | 2,000
Recyclables     | 0           | 2,000