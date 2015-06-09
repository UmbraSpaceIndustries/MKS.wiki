# USI Kolonization System (UKS) Mark-II Modules (Life Support)
_This is based on source code for [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588-1-0-2-USI-Kolonization-Systems-%28MKS-OKS%29-%280-30-2%29-2015-05-15) version 0.30.4_

* [Overview](#overview)
* [Pioneer Module](#pioneer)
* [Power Distribution Unit](#pdu)
* [Inflatable Habitation Module](#habitation)
* [Workspace Module](#workspace)
* [Aeroponics Module](#aeroponics)
* [Kerbitat](#kerbitat)
* [Inflatable Agricultural Module](#agriculture)

##<a name="overview">Overview
UKS Mark-II modules are the starting point for new orbiting and ground stations. These are 2.5m parts and all modules have a ground base design (MKS) and an orbital design (OKS). Mark-II modules are focused on general life support and are necessary first steps before moving on to Mark-III modules which are focused on resource processing and manufacturing. Parts will unlock at different points whether you are playing with the stock tech tree or are using the Community Tech Tree and are noted with each component. This guide assumes [Community Tech Tree 2.1](http://forum.kerbalspaceprogram.com/threads/100385-1-02-Community-Tech-Tree-2-1-last-updated-06-05-15).

Players should review [[Workload Efficiency and Load of UKS Modules|Efficiency and Load]] to understand how converters operate in UKS, as well as [[Life Support|Life Support]] to understand how kerbal life support functions.

---
##<a name="pioneer">Pioneer Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 5 Hydroponics
* Capacity: 2; Workspace 1; Living space: 0

Pioneer Module is the first that players will generally unlock. It's designed to be a bootstrap module, providing the very basics in base/station survivability. The Pioneer Module contains the same functionality as the stock science laboratory, and includes a greenhouse converter with a 50% economic conversion rate from mulch to supplies (internalizing the organics step) allowing it to double the duration of any provided supplies. It offers some basic storage including a large capacity battery and has a command module that allows it to function even when unmanned. MKS and OKS versions are functionally identical.

Greenhouse Converter Production (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 6           |
Mulch          | 0.0002      |
Supplies       |             | 0.0001
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 machinery required for full operation

Storage

Resource       | Default Qty | Max Qty
---------------|-------------|------------
ElectricCharge | 10,000      | 10,000
Organics       | 0           | 500
Machinery      | 200         | 2,000
Recyclables    | 0           | 2,000

---
##<a name="pdu">Power Distribution Unit
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 6 Nuclear Power
* Capacity: 2; Workspace 1; Living space: 0

Power Distribution Unit (PDU) is typically the 2nd module players will unlock. It's an efficient nuclear reactor that must be staffed for higher power generation rates. The PDU includes a PDU converter with a 66% economic conversion rate from enriched uranium to depleted uranium. It offers some basic storage including a large capacity battery and has a command module that allows it to function even when unmanned. MKS and OKS versions are functionally identical.

PDU Converter Production (at 100% workload efficiency):

Resource        | Consumes    | Produces
----------------|-------------|------------
ElectricCharge  |             | 1500
EnrichedUranium | 0.0000075   |
DepletedUranium |             | 0.0000050
XenonGas        |             | 0.000025

Storage

Resource        | Default Qty | Max Qty
----------------|-------------|------------
EnrichedUranium | 250         | 250
DepletedUranium | 0           | 250
ElectricCharge  | 120,000     | 120,000
XenonGas        | 0           | 250

---
##<a name="habitation">Inflatable Habitation Module
Inflatable Habitation Modules are the only way currently to create living space on your vessels which contributes to kerbal happiness, and therefore workload efficiency. Inflatable Habitation Modules vary between MKS and OKS. MKS Habitation Module unlocks later and has living space for fewer kerbals, but it is cheaper and is portable and can be moved in-situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed. Further, it provides an efficiency boost to the [Kerbitat Module](#kerbitat). OKS Habitation Module can also be occupied and increases the capacity of the vessel. Modules must be inflated for living space to be recognized for workload efficiency. 

### OKS Inflatable Habitation Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short Term Habitation
* Capacity: 10; Workspace 0; Living space: 10

### MKS Inflatable Habitation Module
* Stock unlock: Tier 5 Specialized Construction; CTT unlock: Tier 8 Long Term Habitation
* Capacity: 0; Workspace 0; Living space: 2

---
##<a name="workspace">Workspace Module
Workspace Modules are designed to create workspace in your vessel faster/cheaper than adding modules that contain converters. This will help boost workload efficiency but modules must be inflated to be recognized. Inflatable Workspace Modules also vary from MKS to OKS. MKS Workspace Module unlocks later and has fewer workspaces, but does have capacity for one kerbal. MKS Workspace Modules are intended to be bolted to the top of a standard Mark-II Module.

### OKS Workspace Module
* Stock unlock: Tier 4 Advanced Construction;  CTT unlock: Tier 7 Short Term Habitation
* Capacity: 0; Workspace 4; Living space: 0

### MKS Workspace Module
* Stock unlock: Tier 5 Specialized Construction;  CTT unlock: Tier 8 Long Term Habitation
* Capacity: 1; Workspace 2; Living space: 0

---
##<a name="aeroponics">Aeroponics Module
* Stock unlock: Tier 5 Specialized Construction;  CTT unlock: Tier 8 Long Term Habitation
* Capacity: 2; Workspace 1; Living space: 0

Aeroponics Module combined with the [Kerbitat](#kerbitat) make up the advanced life support system and are intended to take over from the Pioneer Module in late game. The module includes a greenhouse converter with a 90% economic conversion rate from mulch to organics. It also includes a cultivator which can convert water and substrate into organics, providing means for a closed-loop life support system using in-situ resource extraction. It offers some basic storage including a large capacity battery. MKS and OKS versions are functionally identical. Aeroponics Modules get a direct workload efficiency boost from Inflatable Agricultural Modules. The MKS Aeroponics Module gets a boost of 200% from the [MKS Inflatable Agricultural Module](#agricultural) and the OKS Aeroponics Module gets a boost of 500% from the [OKS Inflatable Agricultural Module](#agricultural). This boost allows the unit to function efficiently even when unstaffed.

Greenhouse Converter Production (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Mulch          | 0.00005     |
Organics       |             | 0.000045
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 machinery required for full operation

Cultivator Converter Production (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Water          | 0.00025     |
Substrate      | 0.00025     |
Organics       |             | 0.00005
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 machinery required for full operation

Storage

Resource       | Default Qty | Max Qty
---------------|-------------|------------
ElectricCharge | 10,000      | 10,000
Machinery      | 200         | 2,000
Recyclables    | 0           | 2,000

---
##<a name="kerbitat">Kerbitat Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 5 Hydroponics
* Capacity: 2; Workspace 1; Living space: 0

Kerbitat Module combined with the [Agricultural Module](#agricultural) make up the advanced life support system and are intended to take over from the Pioneer Module in late game. The module includes a habitat converter with a 100% economic conversion rate from organics to supplies, providing a 90% economic conversion rate from mulch to supplies.  It offers some basic storage including a large capacity battery. MKS and OKS versions are functionally identical. Kerbitat Modules get a direct workload efficiency boost from Inflatable Habitation Modules. The MKS Kerbitat Module gets a boost of 200% from the [MKS Inflatable Habitation Module](#habitation) and the OKS Kerbitat Module gets a boost of 1000% from the [OKS Inflatable Habitation Module](#habitation). This boost allows the unit to function efficiently even when unstaffed.

Habitation Converter Production (at 100% workload efficiency):

Resource       | Consumes    | Produces
---------------|-------------|------------
ElectricCharge | 12          |
Organics       | 0.0001      |
Supplies       |             | 0.0001
Machinery      | 0.000001    |
Recyclables    |             | 0.000001
2000 machinery required for full operation

Storage

Resource       | Default Qty | Max Qty
---------------|-------------|------------
ElectricCharge | 10,000      | 10,000
Organics       | 0           | 500
Machinery      | 200         | 2,000
Recyclables    | 0           | 2,000

---
##<a name="agricultural">Inflatable Agricultural Module
Agricultural Modules are designed to directly boost the workload efficiency of the [Aeroponics Module](#aeroponics) when inflated.  MKS Agricultural Module unlocks later and provides a smaller boost, but it is cheaper and is portable and can be moved in situ if [Kerbal Attachment System (KAS)](http://forum.kerbalspaceprogram.com/threads/92514-1-0-2-Kerbal-Attachment-System-%28KAS%29-0-5-1) is installed. Both MKS and OKS have the same amount of storage.

### OKS Agricultural Module
* Stock unlock: Tier 4 Advanced Construction;  CTT unlock: Tier 7 Short Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

### MKS Agricultural Module
* Stock unlock: Tier 5 Specialized Construction;  CTT unlock: Tier 8 Long Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

Storage

Resource        | Default Qty | Max Qty
----------------|-------------|------------
Organics        | 0           | 1000
Water           | 0           | 1000
Substrate       | 0           | 1000

