# UKS MK-II Modules (Life Support)
_This is based on source code for [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588), and is currently being updated from version 0.31.6 to 0.40.2.  Individual Sections have their version # listed.

* [Overview](#overview)
* [Pioneer Module](#pioneer)
* [Power Distribution Unit](#pdu)
* [Habitation Ring](#habitation)
* [Workspace Module](#workspace)
* [Aeroponics Module](#aeroponics)
* [Kerbitat](#kerbitat)
* [Agricultural Module](#agricultural)

## <a name="overview">Overview
UKS MK-II modules are the starting point for new orbiting and ground stations. These are 2.5m parts and most modules have a ground design (Modular Kolony System or MKS) and an orbital design (Orbital Kolony System or OKS). MK-II modules are focused on general life support and are necessary first steps before moving on to MK-III modules which are focused on resource processing and manufacturing. Parts will unlock at different points whether you are playing with the stock tech tree or are using the Community Tech Tree and are noted with each component. This guide assumes [Community Tech Tree 2.4](http://forum.kerbalspaceprogram.com/threads/100385).

Players should review [[Workload Efficiency and Load of UKS Modules|Efficiency and Load]] to understand how converters operate in UKS, as well as [[Life Support|Life Support]] to understand how Kerbal life support functions.

---
## <a name="pioneer">Pioneer Module [0.40.2]
* Stock unlock: Tier 4 _Advanced Construction_; CTT unlock: Tier 8 _Long Term Habitation_
* Crew Capacity: 2; Workspace 1; Living space: 0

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
## <a name="pdu">Power Distribution Unit [0.40.2] 
* Stock unlock: Tier 5 _Specialized Construction_; CTT unlock: Tier 6 _Nuclear Power_
* Capacity: 2; Workspace 1; Living space: 0

The Power Distribution Unit (PDU) is typically the 2nd module players will unlock. It serves a dual function as both Nuclear Power Plant, and Power Distributor to any base part within 2 kilometers.  Its efficient nuclear reactor can be staffed for higher power generation rates, and works by converting `EnrichedUranium` to `DepletedFuel` at 67% efficiency, yielding the remainder as Xenon Gas. It offers some basic storage including a large capacity battery and has a command module that allows it to function even when unmanned. There is only an MKS version at this time.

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
## <a name="habitation">OKS Habitation Ring [0.40.2]
* Stock unlock: Tier 4 _Advanced Construction_; CTT unlock: Tier 8 _Long Term Habitation_
* Capacity: 10; Workspace 0; Living space: 10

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
## <a name="workspace">Workspace Module [0.31.6]
Workspace Modules are designed to create workspace in your vessel faster/cheaper than adding modules that contain converters. This will help boost workload efficiency but modules must be inflated to be recognized. Inflatable Workspace Modules also vary from MKS to OKS. MKS Workspace Module has fewer workspaces, but does have capacity for one Kerbal. MKS Workspace Modules are intended to be bolted to the top of a standard MK-II Module.

### OKS Workspace Module [0.31.6]
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 0; Workspace 4; Living space: 0

OKS Inflatable Workspaces are designed to directly boost the workload efficiency of the [[MK-III Fabricator|MK III – Refining and Manufacturing#fabrication]] and [[MK-III Refinery|MK III – Refining and Manufacturing#refinery]].  Module must be inflated for workspace to be recognized for workload efficiency.

### MKS Workspace Module [0.31.6]
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 1; Workspace 2; Living space: 0

---
## <a name="aeroponics">Aeroponics Module [0.31.6]
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 2; Workspace 1; Living space: 0

An Aeroponics Module combined with a [Kerbitat](#kerbitat) make up the advanced life support system and are intended to take over from the Pioneer Module in late game. The module includes a greenhouse converter with a 90% economic conversion rate from `Mulch` to `Organics`. It also includes a cultivator which can convert `Water` and `Substrate` into `Organics`, providing means for a closed-loop life support system using in-situ resource extraction. It offers some basic storage including a large capacity battery. MKS and OKS versions are functionally identical. Aeroponics Modules get a direct workload efficiency boost from Inflatable Agricultural Modules. The MKS Aeroponics Module gets a boost of 200% from the [[MK-V Inflatable Agricultural Module|MK-V – Exploration#MKV_AgModule]] and the OKS Aeroponics Module gets a boost of 500% from the [OKS Agricultural Module](#agricultural). This boost allows the unit to function efficiently even when unstaffed.

If you have USI Life Support installed the Aeroponics Modules can get another boost of 400% from the Nom-O-Matic 25000.

**Greenhouse Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Mulch          | 0.00005     |
Organics       |             | 0.000045
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Agroponics Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Mulch          | 0.00005     |
Fertilizer     | 0.0000025   |
Organics       |             | 0.0000525
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Cultivator Converter Production (MKS Version)** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Water          | 0.0005      |
Substrate      | 0.0005      |
Organics       |             | 0.00005
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Cultivator Converter Production (OKS Version)** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Water          | 0.000625    |
Substrate      | 0.000625    |
Organics       |             | 0.00005
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource       | Default Qty | Max Qty
---------------|-------------|------------
ElectricCharge | 10,000      | 10,000
Machinery      | 200         | 2,000
Recyclables    | 0           | 2,000

---
## <a name="kerbitat">Kerbitat Module [0.31.6]
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 2; Workspace 1; Living space: 0

A Kerbitat Module combined with an [Agricultural Module](#agricultural) make up the advanced life support system and are intended to take over from the Pioneer Module in late game. The module includes a habitat converter with a 100% economic conversion rate from `Organics` to `Supplies`, providing a 90% economic conversion rate from `Mulch` to `Supplies`. It offers some basic storage including a large capacity battery. MKS and OKS versions are functionally identical. Kerbitat Modules get a direct workload efficiency boost from Inflatable Habitation Modules. The MKS Kerbitat Module gets a boost of 200% from the [[MK-V Inflatable Habitation Module|MK-V – Exploration#MKV_HabModule]] and the OKS Kerbitat Module gets a boost of 500% from the [OKS Habitation Ring](#habitation). This boost allows the unit to function efficiently even when unstaffed.

**Habitat Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Organics       | 0.0001      |
Supplies       |             | 0.0001
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 `Machinery` required for full operation

**Storage**

Resource       | Default Qty | Max Qty
---------------|-------------|------------
ElectricCharge | 10,000      | 10,000
Machinery      | 200         | 2,000
Recyclables    | 0           | 2,000

---
## <a name="agricultural">OKS Agricultural Module [0.31.6]
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

Agricultural Modules are designed to directly boost the workload efficiency of the [OKS Aeroponics Module](#aeroponics) when inflated.

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
Organics        | 0           | 1,000
Water           | 0           | 1,000
Substrate       | 0           | 1,000
Fertilizer      | 0           | 1,000
Mulch           | 0           | 1,000