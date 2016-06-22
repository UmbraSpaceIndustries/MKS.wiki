# UKS MK-V Modules – Exploration
_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.40.4_

* [Overview](#overview)
* [MK-V Life Support](#MKV_LS)
    * [MK-V 'Scout' Command Pod](#MKV_Pod)
    * [MK-V 'Koala' Colony Hub](#MKV_Lander)
    * [MK-V Scout-200 Power Pack](#MKV_PowerPack)
    * [MK-V Airlock](#MKV_Airlock)
    * [MK-V Auxiliary Control Module](#MKV_AuxCon)
    * [MK-V Comm-Lab](#MKV_CommPak)
* [Construction](#MKV_Construction)
    * [UKS Ball Hub](#MKV_BallHub)
    * [MK-V Attachment Point](#MKV_MountPoint)
* [Inflatables](#MKV_Inflatables)
    * [MK-V Agricultural Module](#MKV_AgModule)
    * [MK-V Habitation Module](#MKV_HabModule)
    * [MK-V Inflatable Workshop](#MKV_Workshop)
* [Resources](#MKV_Resources)
    * [MK-V Regolith Sifter](#MKV_Sifter)
    * [MK-V Smelt-O-Matic Portable Smelter](#MKV_Smelter)
    * [MK-V Crush-O-Matic Portable Extractor](@MKV_Crusher)
    * [MK-V Supply Redi-Pak (1)](#MKV_SaddleTank)
    * [MK-V Supply Redi-Pak (2)](#MKV_SupPak)
    * [MK-V Inflatable Logistics Module](#MKV_ILM)
* [Logistics](#MKV_Logistics)
    * [MK-V Logistics Rover](#MiniRover)

![](http://i.imgur.com/U9Nt6nB.png)

## <a name="overview">Overview
UKS MK-V 'Ranger' modules are the first parts players will encounter and are designed to ease players into colony building with manageable components that can be expanded to accommodate growth. 

* Core components are the _Koala_ colony hub and matching _Scout_ 2-man command pod. The command pod has built in avionics so even a scientist can land it. The _Koala_ is also suitable to be mounted below a one-man lander can.
* An outfitted colony pod (capsule, hub and four modules) will fit in a flared 2.5m fairing such as from KW Rocketry.
* Includes a logistics rover part that will fit in a 2.5m smooth fairing.

Players should review [[Workload Efficiency and Load of UKS Modules|Efficiency and Load]] to understand how converters operate in UKS. If you chose to install either USI-LS or TAC-LS it is strongly advised to understand how disconnected bases work (if you want your kerbals alive in one of those), and also reading [[Life Support|Life Support]] to understand how kerbal life support functions. 

---
## <a name="MKV_LS">Life Support
The MK-V Command Pod ('Scout') and Colony Hub ('Koala') are the core life support components on which all other components are attached. Both have four attachment points for inflatables or radial modules including a decaying RTG for power, airlock, control module, and lab.

---
### <a name="MKV_Pod">MK-V 'Scout' Command Pod
* Stock unlock: Tier 4 _Advanced Construction_; CTT unlock: Tier 7 _Short-Term Habitation_
* Capacity: 2; Workspace 1; Living space: 0

Available at start, seats two and includes a Level 2 SAS so that non-pilots can operate the vessel. 

**Life Support Recycler**

Attribute       | Value 
----------------|-------------
Crew Supported  | 2      
Recycle %       | 25          
EC Consumption  | 1    

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
ElectricCharge   | 150         | 150
ReplacementParts|  200|200


---
### <a name="MKV_Lander">MK-V 'Koala' Colony Hub
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 0; Workspace 1; Living space: 0

The Koala Colony Hub is a small workspace module that provides integrated landing gear and mounting points for inflatable modules. It is intended to be mounted below a Scout Command Pod. 

Can store parts if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
ElectricCharge   | 400         | 400

---
### <a name="MKV_PowerPack">MK-V Scout-200 Power Pack
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 0; Workspace 0; Living space: 0
* Crew Bonus 0.5; Max Efficiency 1

Early-stage power generator that functions as a steadily decaying RTG with a duration of approximately 1,000 days. It cannot be refueled, and power cannot be throttled. If an engineer is present it can be used as a power distributor and a converter, meaning it can be used to distribute power supply to any vessel within a 500m range that contains at least one MKS converter or to draw power supply from any vessel within a 500m range that contains at least one MKS distributor.

It cannot be used in unmanned vessels because it'd have 0% productivity, meaning 0 EC produced. However even a 0 star pilot should be able to draw a small amount of EC from it, proportional to the productivity associated with him.

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Generator Production** (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|----------
Plutonium-238    | 0.000001    |
ElectricCharge   |             | 50
20 `Plutonium-238` required for full operation

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
ElectricCharge   | 1000        | 1000
Plutonium-238    | 20          | 20

---
### <a name="MKV_Airlock">MK-V Airlock
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 1; Workspace 0; Living space: 0

Small airlock designed for Koala Command Hub and MK-II modules. 

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

---
### <a name="MKV_AuxCon">MK-V Auxiliary Control Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 1; Workspace 0; Living space: 0

Serves as a small attachable command module for components that lack a command module. Requires 1 kerbal for operation. Can store science experiments. Contains a built-in deployable antenna. If an engineer is present it can be used as a power distributor and a converter, meaning it can be used to distribute power supply to any vessel within a 500m range that contains at least one MKS converter or to draw power supply from any vessel within a 500m range that contains at least one MKS distributor.


Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
ElectricCharge   | 500         | 500

---
### <a name="MKV_CommPak">MK-V Comm-Lab
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 1; Workspace 0; Living space: 0
* Science: 150; Data 150; Data/Science Conversion: 3:1

Serves as a small attachable low-efficiency science laboratory. Requires 1 scientist for operation. Can store and reset science experiments. Contains a built-in deployable antenna. Stores 150 data/150 science compared to 500 data/500 science for the Mobile Processing Laboratory or 1500/1500 for the MKIII Academy. Has a lower conversion ratio than the Mobile Processing Laboratory, requires one crew, and operates more slowly.

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
ElectricCharge   | 500         | 500

---
## <a name="MKV_Construction">Construction
Includes small ball hub and a radial attachment point for science experiments and other small components. 

---
### <a name="MKV_BallHub">UKS Ball Hub
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

A 4-way hub for MK-V modules. 

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

---
### <a name="MKV_MountPoint">MK-V Attachment Point
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

Structural utility for mounting science experiments and other surface attachable parts. Contains a small battery. 

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
ElectricCharge   | 1000        | 1000

---
## <a name="MKV_Inflatables">Inflatables
Attach radially to the colony hub but also serve as efficiency parts for MKS (Mk-II and Mk-III) parts that will be deployed later. 

---
### <a name="MKV_AgModule">MK-V Agricultural Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity(if inflated): 2; Workspace 1; Living space: 0
* Crew Bonus: 1 (Primary Scientist, Secondary Engineer)

An Expandable module that performs both as an early low-efficiency greenhouse and later as an efficiency part for the MKS Aeroponics module. It does not work as an efficiency part for the OKS Aeroponics module.  For best efficiency, use a scientist in the module or an engineer (for reduced efficiency). Pilots give no added efficiency bonus.

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Agroponics Converter Production** (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|----------
ElectricCharge   | 3           |
Mulch            | 0.002       |
Fertilizer       | 0.00025     |
Supplies         |             | 0.00225
Machinery        | 0.00001     |
Recyclables      |             | 0.00001
200 machinery required for full operation

**Life Support Recycler**

Attribute       | Value 
----------------|-------------
Crew Supported  | 2      
Recycle %       | 25          
EC Consumption  | 1    

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
Mulch            | 0           | 200
Supplies         | 0           | 200
Fertilizer       | 20          | 200
Machinery        | 200         | 200

---
### <a name="MKV_HabModule">MK-V Habitation Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 4; Workspace 0; Living space: 4

Expandable module that performs as an early low-efficiency habitat.  No longer provides synergy with Kerbitat.

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Habitat**

Attribute       | Value 
----------------|-------------
Kerbal-Months   | 3.75      
Crew Affected   | 10          
Hab Multiplier  | 0       

**Life Support Recycler**

Attribute       | Value 
----------------|-------------
Crew Supported  | 2    
Recycle %       | 25          
EC Consumption  | 1    

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
Supplies         | 0           | 200
Mulch            | 0           | 200

### <a name="MKV_Workshop">MK-V Inflatable Workshop
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 4; Workspace 4; Living space: 0
* Crew Bonus 0.5; Max Efficiency 1

Expandable module that performs both as an early low-efficiency `Machinery` and `MaterialKits` converter and later as an efficiency part for the MK-III Fabricator module.

It needs specialized parts, which cannot be built but can be obtained by salvaging vessel parts. Remember to add sufficient specializer containers to the specific vessel that is performing the salvaging, or you may lose those precious resources. When salvaging you have a 25% return on the equivalent rocket parts of the salvaged part. That means that you could produce and salvage parts repeatedly without ever running out of specialized parts.

See [Fabrication Module](https://github.com/BobPalmer/MKS/wiki/MK-III-%E2%80%93-Refining-and-Manufacturing#fabrication) for more info on scrapping and recycling.

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Machinery Converter Production** (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|----------
ElectricCharge   | 3           |
Metals           | 0.3         |
Chemicals        | 0.3         |
Polymers         | 0.3         |
SpecializedParts | 0.1         | 
Machinery        |             | 1
Machinery        | 0.00001     |
Recyclables      |             | 0.00001
200 machinery required for full operation

**MaterialKits Converter Production** (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|----------
ElectricCharge   | 3           |
Metals           | 0.25        |
Chemicals        | 0.25        |
Polymers         | 0.25        |
SpecializedParts | 0.25        | 
MaterialKits     |             | 2.835
Machinery        | 0.00001     |
Recyclables      |             | 0.00001
200 machinery required for full operation

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
MaterialKits     | 200         | 200
SpecializedParts | 0           | 200
Machinery        | 200         | 200

---
## <a name="MKV_Resources">Resources
Attach radially to the colony hub and provide low-efficiency in-situ resource extraction and conversion, as well as resource storage. 

---
### <a name="MKV_Sifter">MK-V Regolith Sifter
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 0; Workspace 0; Living space: 0
* Crew Bonus 0.5; Max Efficiency 1

The MK-V Regolith Sifter can be used to turn 'Dirt' into valuable materials depending on the planetary makeup.  The extraction rate is a function of the resource concentration at that location. Extraction rate is increased on vessels manned by a scientist. Extraction will consume ElectricCharge and will continue even when the vessel is out of focus and under warp. Later serves as an efficiency part for the MK-III Refinery module.

Works only on resources that have a concentration of at least 2,5%.

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
Machinery        | 200         | 200

---
### <a name="MKV_Smelter">MK-V Smelt-O-Matic Portable Smelter
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 0; Workspace 0; Living space: 0
* Crew Bonus 0.5; Max Efficiency 1

The MK-V Smelt-O-Matic Portable Smelter can process extracted resources into refined resources; Minerals -> Chemicals, Substrate -> Polymers, MetallicOre -> Metals. Operates extremely slowly and inefficiently (1% conversion rate) but available very early. Later serves as an efficiency part for the MK-III Refinery module.

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Metal Production** (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|----------
ElectricCharge   | 3           | 
MetallicOre      | 2.5         |
Metals           |             | 0.025
Machinery        | 0.00001     | 
Recyclables      |             | 0.00001
200 `Machinery` required for full operation

**Chemicals Production** (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|----------
ElectricCharge   | 3           | 
Minerals         | 2.5         |
Chemicals        |             | 0.025
Machinery        | 0.00001     | 
Recyclables      |             | 0.00001
200 `Machinery` required for full operation

**Polymers Production** (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|----------
ElectricCharge   | 3           | 
Substrate        | 2.5         |
Polymers         |             | 0.025
Machinery        | 0.00001     | 
Recyclables      |             | 0.00001
200 `Machinery` required for full operation

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
Machinery        | 200         | 200


### <a name="MKV_Crusher">MK-V Crush-O-Matic Portable Extractor
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 0; Workspace 0; Living space: 0
* Crew Bonus 0.5; Max Efficiency 1

The MK-V Crush-O-Matic Portable Extractor can extract resources from mined material: Hydrates -> Water and Gypsum -> Fertilizer. Later serves as an efficiency part for the MK-III Refinery module.

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Water Production** (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|----------
ElectricCharge   | 3           | 
Hydrates         | 2.5         |
Water            |             | 0.025
Machinery        | 0.00001     | 
Recyclables      |             | 0.00001
200 `Machinery` required for full operation

**Fertilizer Production** (at 100% workload efficiency):

Resource         | Consumes    | Produces
-----------------|-------------|----------
ElectricCharge   | 3           | 
Gypsum           | 2.5         |
Fertilizer       |             | 0.025
Machinery        | 0.00001     | 
Recyclables      |             | 0.00001
200 `Machinery` required for full operation

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
Machinery        | 200         | 200


---
### <a name="MKV_SaddleTank">MK-V Supply Redi-Pak
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

Small attachable storage module that can contain: `LiquidFuel`, `Oxidizer`; `Water`; `Chemicals`; `Organics`; `Mulch`; `LqdHydrogen`; `LiquidFuel`; `MonoPropellant`

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
LiquidFuel       | 0           | 112.5
Oxidizer         | 0           | 137.5
                 |             |
Water            | 0           | 1250
                 |             |
Chemicals        | 0           | 1250
                 |             |
Organics         | 0           | 1250
                 |             |
Mulch            | 0           | 1250
                 |             |
LqdHydrogen      | 0           | 1250
                 |             |
LiquidFuel       | 0           | 250
                 |             |
MonoPropellant   | 0           | 250

---
### <a name="MKV_SupPak">MK-V Supply Redi-Pak
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

Small attachable storage module that can contain: `MetallicOre`; `Uraninite`; `Substrate`; `Minerals`; `Karbonite`; `ExoticMinerals` and `RareMetals`; `RocketParts`; `Metals`; `EnrichedUranium` and `DepletedUranium`; `Polymers`; `Supplies`; `Ore`; `Machinery`; `Recyclables`; `SpecializedParts`; `Fertilizer`

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Storage**

Resource         | Default Qty | Max Qty
-----------------|-------------|----------
MetallicOre      | 0           | 1250
                 |             |
Uraninite        | 0           | 1250
                 |             |
Substrate        | 0           | 1250
                 |             |
Minerals         | 0           | 1250
                 |             |
Karbonite        | 0           | 1250
                 |             |
ExoticMinerals   | 0           | 625
RareMetals       | 0           | 625
                 |             |
RocketParts      | 0           | 250
                 |             |
Metals           | 0           | 1250
                 |             |
EnrichedUranium  | 0           | 625
DepletedUranium  | 0           | 625
                 |             |
Polymers         | 0           | 1250
                 |             |
Supplies         | 0           | 1250
                 |             |
Ore              | 0           | 250
                 |             |
Machinery        | 0           | 1250
                 |             |
Recyclables      | 0           | 1250
                 |             |
SpecializedParts | 0           | 1250
                 |             |
Fertilizer       | 0           | 1250

---
### <a name="MKV_ILM">MK-V Inflatable Logistics Module
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation
* Capacity: 0; Workspace 0; Living space: 0

Expandable storage module that can contain: `MetallicOre, Substrate, Minerals, Water`; `Chemicals, Polymers, Metals`; `Machinery, Recyclables, RocketParts`; `LiquidFuel, Oxidizer, Karbonite`; `MonoPropellant, SolidFuel, LqdHydrogen`; `Supplies, Mulch, Organics`

Can be installed/moved in-situ if [Kerbal Inventory System (KIS)](http://forum.kerbalspaceprogram.com/threads/113111) is installed.

**Storage**

Resource         | Default Qty | Deflated | Inflated
-----------------|-------------|----------|----------
MetallicOre      | 0           | 17.5     | 1,750
Substrate        | 0           | 17.5     | 1,750
Minerals         | 0           | 17.5     | 1,750
Water            | 0           | 17.5     | 1,750
                 |             |          |
Chemicals        | 0           | 23       | 2,300
Polymers         | 0           | 23       | 2,300
Metals           | 0           | 23       | 2,300
                 |             |          |
Machinery        | 0           | 23       | 2,300
Recyclables      | 0           | 23       | 2,300
RocketParts      | 0           | 4.6      | 460
                 |             |          |
LiquidFuel       | 0           | 4.6      | 460
Oxidizer         | 0           | 4.6      | 460
Karbonite        | 0           | 23       | 2,300
                 |             |          |
MonoPropellant   | 0           | 4.6      | 460
SolidFuel        | 0           | 4.6      | 460
LqdHydrogen      | 0           | 23       | 2,300
                 |             |          |
Supplies         | 0           | 23       | 2,300
Mulch            | 0           | 23       | 2,300
Organics         | 0           | 23       | 2,300
