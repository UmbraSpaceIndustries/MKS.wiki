#UKS Mark-V Modules (Exploration)
_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588-1-0-2-USI-Kolonization-Systems-%28MKS-OKS%29-%280-30-2%29-2015-05-15) version 0.31.1_

* [Overview](#overview)
* [MK-V 'Scout' Command Pod](#MKV_Pod)
* [MK-V 'Koala' Lander/Colony Hub](#MKV_Lander)
* [UKS Ball Hub](#MKV_BallHub)
* [MK-V Agricultural Module](#MKV_AgModule)
* [MK-V Habitation Module](#MKV_HabModule)
* [MK-V Inflatable Workshop](#MKV_Workshop)
* [MK-V Inflatable Logistics Module](#MKV_ILM)
* [MK-V Supply Redi-Pak](#MKV_SupPak)
* [MK-V Scout-200 Power Pack](#MKV_PowerPak)
* [MK-V Attachment Point](#MKV_MountPoint)
* [MK-V Airlock](#MKV_Airlock)
* [MK-V Auxiliary Control Module](#MKV_AuxCon)
* [MK-V Comm-Lab](#MKV_CommPak)
* [MK-V Regolith Sifter](#MKV_Sifter)
* [MK-V Smelt-O-Matic Portable Smelter](#MKV_Smelter)

##<a name="overview">Overview
UKS Mark-V 'Ranger' modules are the first parts players will encounter and are designed to ease players into colony building with manageable components that can be expanded to accommodate growth. 

* Core components are the _Koala_ colony hub and matching _Scout_ 2-man command pod. The command pod has built in avionics so even a scientist can land it. The _Koala_ is also suitable to be mounted below a one-man lander can
* An outfitted colony pod (capsule, hub and four modules) will fit in a flared 2.5m fairing such as from KW Rocketry.
* Includes a logistics rover that will fit in a 2.5m smooth fairing.

Players should review [[Workload Efficiency and Load of UKS Modules|Efficiency and Load]] to understand how converters operate in UKS, as well as [[Life Support|Life Support]] to understand how kerbal life support functions.

---
##<a name="MKV_Pod">MK-V 'Scout' Command Pod
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 2; Workspace 1; Living space: 0

Available at start, seats two and includes a Level 2 SAS so that non-pilots can operate the vessel. 

__Storage__

Resource       | Default Qty | Max Qty
---------------|-------------|------------
ElectricCharge | 150         | 150

---
##<a name="MKV_Lander">MK-V 'Koala' Colony Hub
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 0; Workspace 1; Living space: 0

The Koala Colony Hub is a small workspace module that provides integrated landing gear and mounting points for inflatable modules. It is intended to be mounted below a Scout Command Pod. 

__Storage__

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 400         | 400

---
##<a name="MKV_BallHub">UKS Ball Hub
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 0; Workspace 0; Living space: 0

A 4-way hub for Mark-V modules. 

---
##<a name="MKV_AgModule">MK-V Agricultural Module
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 0; Workspace 0; Living space: 0

Expandable module that performs both as an early low-efficiency greenhouse and later as an efficiency part for the MKS Aeroponics module. It does not work as an efficiency part for the OKS Aeroponics module.

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

__Greenhouse Converter Production__ (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 3           |
Mulch          | 0.0001      |
Organics       |             | 0.000075
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
200 machinery required for full operation

__Agroponics Converter Production__ (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 3           |
Mulch          | 0.0001      |
Fertilizer     | 0.00002     |
Organics       |             | 0.00012
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
200 machinery required for full operation

__Storage__

Resource       | Default Qty | Max Qty
---------------|-------------|------------
Mulch          | 0           | 200
Organics       | 0           | 200
Fertilizer     | 0           | 200
Machinery      | 200         | 200

---
##<a name="MKV_HabModule">MK-V Habitation Module
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 4; Workspace 0; Living space: 4

Expandable module that performs both as an early low-efficiency habitat and later as an efficiency part for the MKS Kerbitat module. It does not work as an efficiency part for the OKS Kerbitat module.

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

__Habitation Converter Production__ (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 3           |
Organics       | 0.0001      |
Supplies       |             | 0.0001
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
200 machinery required for full operation

__Storage__

Resource       | Default Qty | Max Qty
---------------|-------------|------------
Supplies       | 0           | 200
Mulch          | 0           | 200
Organics       | 0           | 200
Machinery      | 200         | 200

##<a name="MKV_Workshop">MK-V Inflatable Workshop
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 4; Workspace 4; Living space: 0

Expandable module that performs both as an early low-efficiency `Machinery` and `RocketParts` and later as an efficiency part for the Mark-III Fabricator module.

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

__Machinery Converter Production__ (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|------------
ElectricCharge   | 3           |
Metals           | 0.025       |
Chemicals        | 0.025       |
Polymers         | 0.025       |
SpecializedParts | 0.025       | 
Machinery        |             | 1
Machinery        | 0.000001    |
Recyclables      |             | 0.000001
200 machinery required for full operation

__Rocket Parts Converter Production__ (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|------------
ElectricCharge   | 3           |
Metals           | 0.025       |
Chemicals        | 0.025       |
Polymers         | 0.025       |
SpecializedParts | 0.025       | 
Machinery        |             | 1
Machinery        | 0.000001    |
Recyclables      |             | 0.000001
200 machinery required for full operation

__Storage__

Resource         | Default Qty | Max Qty
-----------------|-------------|------------
RocketParts      | 0           | 200
SpecializedParts | 0           | 200
Machinery        | 200         | 200

##<a name="MKV_ILM">MK-V Inflatable Logistics Module
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 0; Workspace 0; Living space: 0

Expandable storage module that can contain: `MetallicOre, Substrate, Minerals, Water`; `Chemicals, Polymers, Metals`; `Machinery, Recyclables, RocketParts`; `LiquidFuel, Oxidizer, Karbonite`; `MonoPropellant, SolidFuel, LqdHydrogen`; `Supplies, Mulch, Organics`

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

__Storage__

Resource         | Default Qty | Max Qty
-----------------|-------------|------------
MetallicOre      | 0           | 17.5
Substrate        | 0           | 17.5
Minerals         | 0           | 17.5
Water            | 0           | 17.5
                 |             |
Chemicals        | 0           | 23
Polymers         | 0           | 23
Metals           | 0           | 23
                 |             |
Machinery        | 0           | 23
Recyclables      | 0           | 23
RocketParts      | 0           | 4.6
                 |             |
LiquidFuel       | 0           | 4.6
Oxidizer         | 0           | 4.6
Karbonite        | 0           | 23
                 |             |
MonoPropellant   | 0           | 4.6
SolidFuel        | 0           | 4.6
LqdHydrogen      | 0           | 23
                 |             |
Supplies         | 0           | 4.6
Mulch            | 0           | 4.6
Organics         | 0           | 23

##<a name="MKV_SupPak">MK-V Supply Redi-Pak
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 0; Workspace 0; Living space: 0

Small attachable storage module that can contain: `MetallicOre`; `Uraninite`; `Substrate`; `Minerals`; `Karbonite`; `ExoticMinerals, RareMetals`; `RocketParts`; `Metals`; `EnrichedUranium, DepletedUranium`; `Polymers`; `Supplies`; `Ore`; `Machinery`; `Recyclables`; `SpecializedParts`; `Fertizer`

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

__Storage__

Resource         | Default Qty | Max Qty
-----------------|-------------|------------
MetallicOre      | 0           | 2500
                 |             |
Uraninite        | 0           | 2500
                 |             |
Substrate        | 0           | 2500
                 |             |
Minerals         | 0           | 2500
                 |             |
Karbonite        | 0           | 2500
                 |             |
ExoticMinerals   | 0           | 1250
RareMetals       | 0           | 1250
                 |             |
RocketParts      | 0           | 500
                 |             |
Metals           | 0           | 2500
                 |             |
EnrichedUranium  | 0           | 1250
DepletedUranium  | 0           | 1250
                 |             |
Polymers         | 0           | 2500
                 |             |
Supplies         | 0           | 2500
                 |             |
Ore              | 0           | 2500
                 |             |
Machinery        | 0           | 2500
                 |             |
Recyclables      | 0           | 2500
                 |             |
SpecializedParts | 0           | 2500
                 |             |
Fertizer         | 0           | 2500

---
##<a name="MKV_PowerPack">MK-V Scout-200 Power Pack
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 0; Workspace 0; Living space: 0

Early-stage power generator that functions as a steadily decaying RTG with a duration of approximately 1,000 days. Power cannot be throttled. 

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

__Generator Production__ (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|------------
Plutonium-238    | 0.00001     |
ElectricCharge   |             | 50
200 `Plutonium-238` required for full operation

__Storage__

Resource         | Default Qty | Max Qty
-----------------|-------------|------------
ElectricCharge   | 2000        | 2000
Plutonium-238    | 200         | 200

---
##<a name="MKV_MountPoint">MK-V Attachment Point
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 0; Workspace 0; Living space: 0

Structural utility for mounting science experiments and other surface attachable parts. Contains a small battery. 

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

__Storage__

Resource         | Default Qty | Max Qty
-----------------|-------------|------------
ElectricCharge   | 1000        | 1000

---
##<a name="MKV_Airlock">MK-V Airlock
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 1; Workspace 0; Living space: 0

Small airlock designed for Koala Command Hub and Mark-II modules. 

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

---
##<a name="MKV_AuxCon">MK-V Auxiliary Control Module
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 1; Workspace 0; Living space: 0

Serves as a small attachable command module for components that lack a command modules. Requires 1 kerbal for operation. Can store science experiments. Contains a built-in deployable antenna. 

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

__Storage__

Resource         | Default Qty | Max Qty
-----------------|-------------|------------
ElectricCharge   | 500         | 500

---
##<a name="MKV_CommPak">MK-V Comm-Lab
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 1; Workspace 0; Living space: 0

Serves as a small attachable low-efficiency science laboratory. Requires 1 kerbal for operation. Can store and reset science experiments. Contains a built-in deployable antenna. Stores 150 data/150 science compared to 500 data/500 science for the Mobile Processing Laboratory. Converts 1 data to 3 science compared to 1 data to 5 science for the Mobile Processing Laboratory. Later serves as an efficiency part for the Mark-III Fuel Refinery module.

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

__Storage__

Resource         | Default Qty | Max Qty
-----------------|-------------|------------
ElectricCharge   | 500         | 500

---
##<a name="MKV_Sifter">MK-V Regolith Sifter
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 0; Workspace 0; Living space: 0

The MK-V Regolith Sifter pulse drill can be used to excavate `Minerals`, `MetallicOre`, `Substrate`, and `Water` from planetary surfaces. The extraction rate is a function of the resource concentration at that location. Extraction rate is increased on vessels manned by a scientist. Extraction will consume ElectricCharge and will continue even when the vessel is out of focus and under warp.

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

---
##<a name="MKV_Smelter">MK-V Smelt-O-Matic Portable Smelter
* Stock unlock: Tier 0 Start; CTT unlock: Tier 0 Start
* Capacity: 0; Workspace 0; Living space: 0

The MK-V Smelt-O-Matic Portable Smelter can process extracted resources into refined resources. Operates extremely slowly and inefficiently (1% conversion rate) but available very early. Later serves as an efficiency part for the Mark-III Refinery module.

Can be installed/moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed.

__Metal Production__ (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|------------
ElectricCharge   | 3           | 
MetallicOre      | 2.5         |
Metals           |             | 0.025
Machinery        | 0.00001     | 
Recyclables      |             | 0.00001
200 `Machinery` required for full operation

__Chemicals Production__ (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|------------
ElectricCharge   | 3           | 
Minerals         | 2.5         |
Chemicals        |             | 0.025
Machinery        | 0.00001     | 
Recyclables      |             | 0.00001
200 `Machinery` required for full operation

__Polymers Production__ (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|------------
ElectricCharge   | 3           | 
Substrate        | 2.5         |
Polymers         |             | 0.025
Machinery        | 0.00001     | 
Recyclables      |             | 0.00001
200 `Machinery` required for full operation
