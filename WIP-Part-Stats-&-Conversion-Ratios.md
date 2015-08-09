**UKS Part Stats & Conversion Ratios**

_This is based on source code for [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_

* [Overview](#overview)
* [Pioneer Module](#pioneer)
* [Power Distribution Unit](#pdu)
* [Habitation Ring](#habitation)
* [Workspace Module](#workspace)
* [Aeroponics Module](#aeroponics)
* [Kerbitat](#kerbitat)
* [Agricultural Module](#agricultural)

## <a name="overview">Overview
This page list the stats for all UKS Part modules, including mass, storage capacity, conversion ratios for any converters on the parts. 

For a Description of the parts and their usage, please see the appropriate part page for MK-II, MK-III, or MK-V parts.

For a detailed description of Life Support functions please see the  [[Life Support|Life Support]] to understand how Kerbal life support works within UKS.

Players should also review [[Workload Efficiency and Load of UKS Modules|Efficiency and Load]] to understand how converters operate in UKS.

---

UKS MK-II modules are the starting point for new orbiting and ground stations. These are 2.5m parts and all modules have a ground base design (MKS) and an orbital design (OKS). MK-II modules are focused on general life support and are necessary first steps before moving on to MK-III modules which are focused on resource processing and manufacturing. Parts will unlock at different points whether you are playing with the stock tech tree or are using the Community Tech Tree and are noted with each component. This guide assumes [Community Tech Tree 2.1](http://forum.kerbalspaceprogram.com/threads/100385).

## <a name="pioneer">Pioneer Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 2; Workspace 1; Living space: 0
* Data 500; Science 500; Data/Science Conversion: 5:1

The Pioneer Module is the first that players will generally unlock. It's designed to be a bootstrap module, providing the very basics in base/station survivability. The Pioneer Module contains the same functionality as the stock science laboratory, and includes a greenhouse converter with a 50% economic conversion rate from `Mulch` to `Supplies` (internalizing the `Organics` step) allowing it to double the duration of any provided `Supplies`. It offers some basic storage including a large capacity battery and has a command module that allows it to function even when unmanned. MKS and OKS versions are functionally identical.

**Greenhouse Converter Production** (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 6           |
Mulch          | 0.0002      |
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
Organics       | 0           | 500
Mulch          | 0           | 500

---
## <a name="pdu">Power Distribution Unit
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 6 Nuclear Power
* Capacity: 2; Workspace 1; Living space: 0

The Power Distribution Unit (PDU) is typically the 2nd module players will unlock. It's an efficient nuclear reactor that must be staffed for higher power generation rates. The PDU includes a PDU converter with a 66% economic conversion rate from `EnrichedUranium` to `DepletedUranium`. It offers some basic storage including a large capacity battery and has a command module that allows it to function even when unmanned. MKS and OKS versions are functionally identical.

**PDU Converter Production** (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  |             | 1,500
EnrichedUranium | 0.0000075   |
DepletedUranium |             | 0.0000050
XenonGas        |             | 0.000025

**Storage**

Resource        | Default Qty | Max Qty
----------------|-------------|------------
ElectricCharge  | 120,000     | 120,000
EnrichedUranium | 250         | 250
DepletedUranium | 0           | 250
XenonGas        | 0           | 250

---
## <a name="habitation">OKS Habitation Ring
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 10; Workspace 0; Living space: 10

The Habitation Ring is the only way currently to create living space on your orbital bases which contributes to Kerbal happiness, and therefore workload efficiency. Further, it provides an efficiency boost to the [OKS Kerbitat Module](#kerbitat). The OKS Habitation Ring can also be occupied and increases the capacity of the vessel. Modules must be inflated for living space to be recognized for workload efficiency. 

---
## <a name="workspace">Workspace Module
Workspace Modules are designed to create workspace in your vessel faster/cheaper than adding modules that contain converters. This will help boost workload efficiency but modules must be inflated to be recognized. Inflatable Workspace Modules also vary from MKS to OKS. MKS Workspace Module has fewer workspaces, but does have capacity for one Kerbal. MKS Workspace Modules are intended to be bolted to the top of a standard MK-II Module.

### OKS Workspace Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 0; Workspace 4; Living space: 0

OKS Inflatable Workspaces are designed to directly boost the workload efficiency of the [[MK-III Fabricator|MK III – Refining and Manufacturing#fabrication]] and [[MK-III Refinery|MK III – Refining and Manufacturing#refinery]].  Module must be inflated for workspace to be recognized for workload efficiency.

### MKS Workspace Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 1; Workspace 2; Living space: 0

---
## <a name="aeroponics">Aeroponics Module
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
## <a name="kerbitat">Kerbitat Module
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
## <a name="agricultural">OKS Agricultural Module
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