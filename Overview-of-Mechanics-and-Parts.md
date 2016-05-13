# Overview

_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.40.2_

---
## <a name="concepts" />Concepts

The MKS mod introduces several new concepts to end-game KSP saves that a player may be overwhelmed by.  A brief overview will be offered here, with links to pages with more specific information.

### Converters

A primary concept is the mod expanding use of vanilla KSP converters (Fuel into Electrical Charge) to produce a whole chain of materials and supplies from constituent materials.  The following parts have converters onboard: Mk-V Agriculture, Crusher, Power Pack, Smelter, and Workshop; OKS Aeroponics, Agriculture, Inflatable Workshop; Mk-III Fabricator, Nuke Processor, Refinery, and Sifter; MKS Aeroponics, and Power Distribution Unit.  An off-site spreadsheet of all converters is maintained [here](https://docs.google.com/spreadsheets/d/1CBh6OPvjKjI6SW3rmLt14mUWgv9FEbdCsMQ7PTXK7XU/edit?usp=sharing), and information is also available in each part's listing.

### Life Support Recyclers

When used with USI-LS, TAC-LS, or on its own, the proper modules can be used to reduce Supplies consumption for a number of Kerbals by a percentage, as long as they are fed with Electric Charge.  The following modules have recycling components.  The Kerbitat is special in that it reduces Supplies consumption by an astounding 90%, but consumes water to do so.  These stack.

Name            | Kerbals  |% Recycled 
----------------|----------|-----
MK-V Habitation |2         |25
MK-V 'Scout' Command Pod |2         |25
MK-V  Agriculture |2         |25
OKS Hab Ring |5         |25
OKS Agriculture |5         |25
UKS Aeroponics |5         |50
UKS Pioneer |5         |75
UKS Kerbitat |5         |90*

### Logistics

It's hard to micromanage different resources across distinct base elements on a planet.  To that end, there are parts that allow you to automatically shuttle required resources between the places that need them, even if disconnected, so long as they are within a specific radius (default 500m).  Currently the only part to possess the Planetary Logistics Module is the UKS Inflatable Logistics Module (ILM).

#### Distributed Warehouses
Both the aforementioned UKS Inflatable Logistics Module, and the Mk-V Inflatable Storage Module have a Distributed Warehouse module to allow the management of all resources within their effective radius.

#### Resource Warehouses
Any part that has this module will automatically attempt to balance its resource inventory against other Warehouses within effect radius.  Parts included are: the aforementioned UKS Inflatable Logistics Module and Mk-V Inflatable Storage Module; MK-V Saddle Tank & Supplies Pack; MK-III Nuclear Processer and "Octagonal Landing Module"; OKS Inflatable Storage Module (ISM); UKS Integrated Mobile/Module Bases & Power Distribution Unit.

#### Resource Distributor
Even without dedicated storage of their own, these parts can relay resources between qualified parts within range.  Included are the Logistics Rover and MKS Pioneer.

#### Power Coupler
Any part with this module can automatically and wirelessly receive power between in-range base components.  Note that the UKS Power Distribution Unit is the only part which allows Power Distribution (up to 2 km), and is thus required for any such arrangement.  Other Coupled parts include: MK-V 'Scout' Command Pod, Power-Pack; Logistics Rover; MK-III Akademy, Fabricator, Nuclear Processer, Refiner, and Sifter; and MKS Aeroponics, Pioneer, and Kerbitat.

### Living and Working Spaces
Despite having crew capacity, many parts are not built out for active living or working.  However, some parts are!  The effects of these are detailed more precisely under the Efficiency page, but boil down to having enough space for work and play to keep your Kerbals happy and productive.

Module Name     | Workspace|Living Space 
----------------|----------|-----
MK-V 'Koala' Colony Pod|1|0
MK-V 'Scout' Command Pod|1|0
MK-V Inflatable Workshop|4|0
MK-V Agricultural|1|0
MK-V Habitation|0|???
UKS Aeroponics|1|0
OKS Agriculture|2|0
OKS Habitation Ring|0|10
OKS Inflatable Workspace|4|0
MKS Workspace|2|0
MK-III Fabricator|5|0 
MK-III Nuclear Processor|5|0 
MK-III Refinery|5|0 
MK-III Sifter|5|0 
Part with Crew Capacity X|X/4|0


---
## <a name="tech" />Technology Unlock for Community Tech Tree 2.4
Note that this only lists parts included in the MKS release; USI Life-Support Parts are all unlocked prior to Tier 4.

###Tier 4
- **Advanced Exploration**: Mk-III "UKS Training Akademy"  
- **Specialized Construction**: Mk-III "Industrial Regolith Sifter", Mk-II "UKS Power Distribution Unit", "UKS Orbital Workshop"

###Tier 5
- **Logistics**: "UKS Inflatable Logistics Module (ILM)", OKS Inflatable Storage Module (ISM)

###Tier 6

- **Short Term Habitation**: Mk-V 'Ranger' Modules, Kerbtrail Colony Tube(s), UKS Anchor/Ball Hubs  
- **Advanced Science Tech**: Portable Strip Miner, Industrial Strip Miner, MEU 250/500/750 Drills  

###Tier 7
- **Off-World Robotics**: Mk-III "UKS Nuclear Fuel Processor", Mk-III "UKS Mobile Refinery"  
- **Experimental Science**: Planetary Survey Camera  
- **Long-Term Habitation**:   
   - MKS & OKS: Aeroponics, Pioneer, Kerbitat, Workspace Modules;  
   - MKS Only: Integrated Mobile/Module Base  
   - OKS Only: Agricultural, Hab Ring Modules, Structural Support  

###Tier 8
- **Orbital Assembly**: Mk-III "UKS Fabrication Module"

###Tier 9
- **Orbital Megastructures**: UKS Mobile Launch Platform, UKS Orbital Shipyard