Over time, RoverDude changes and replaces parts.  This page captures parts that are no longer supported in the latest version of MKS.

## The following items were deprecated as of MKS 0.50
# UKS MK-II Modules (Life Support)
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

## The following part was deprecated as of UKS version 0.40.4
---
---
---

## MK V Parts

---
### <a name="MiniRover">MK-V Logistics Rover
* Stock unlock: Tier 4 Advanced Construction
* Capacity: 1; Workspace 0; Living space: 0

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
ElectricCharge   | 500         | 500
Supplies         | 0           | 150
Mulch            | 0           | 150