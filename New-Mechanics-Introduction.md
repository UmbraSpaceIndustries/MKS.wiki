# Overview

_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.40.2_

The MKS mod introduces several new concepts to end-game KSP saves that a player may be overwhelmed by.  A brief overview will be offered here, with links to pages with more specific information.

* [New Resources](#resources)
* [New Modules](#modules)
* [New Kolony Rewards and Bonuses](#kolonies)
* [Community Tech Tree Unlocks](#techCTT)
* [Stock Tech Tree Unlocks](#tech)




---
## <a name="resources" />New Resources

### Life Support (with USI-LS):  
###:green_apple:`Supplies`|:poop:`Mulch`|:seedling:`Fertilizer`  
Kerbals eat `Supplies` and convert them into `Mulch` at 100% rate.  There are ways to produce more `Supplies`, but they all require `Fertilizer`.  Agricultural Agroponics combine `Fertilizer` directly with `Mulch` (and a bit of `Dirt`) to get more `Supplies` at a mild loss of total mass. Aeroponics Cultivation produce entirely new `Supplies` from `Fertilizer`, `Dirt`, and `Water` without a loss of mass.  New `Fertilizer` must be shipped from Kerbin, unless you can find `Gypsum` on the planet's surface.

### Drill-Derived Life Support Precursors:  
###:droplet:`Water`|:earth_americas:`Dirt`|:snowflake:`Hydrate`|:chestnut:`Gypsum`  
All of these can be produced by the appropriate MEU Drill.  `Water` can also be made directly from `Hydrates`.  In addition to the uses of `Dirt` and `Water` with `Fertilizer` highlighted above, `Water` can also be used for a high-efficiency Life Support Recycler, detailed below.  `Hydrate` and `Gypsum`, on the other hand, are another way to get more `Water` and `Fertilizer`, respectively, and serve no other purpose.

### Drill-Derived Industrial Precursors:  
### :white_small_square:`MetallicOre`|:small_orange_diamond:`Minerals`|:black_small_square:`Substrate`  
`MetallicOre`, `Minerals`, and `Substrate` can each be produced by an MEU Drill, and are each the primary ingredient for conversion to  Processed Resources:  `MetallicOre` into `Metals`, `Minerals` into `Chemicals`, and `Substrate` into `Polymers`.  

### Processed Resources:  
###:white_large_square:`Metals`|:large_orange_diamond:`Chemicals`|:black_large_square:`Polymers`  
These resources, besides being quite valuable in and of themselves, are also used to craft more complex resources in the production chain.  Namely, `MaterialKits`, or (with a 10% input of `SpecializedParts`) `Machinery`.  Besides being made from their precursors listed above, they can also be made from `Recyclables`.

### Valuable Commodities:  
###:white_circle:`RareMetals`|:diamond_shape_with_a_dot_inside:`ExoticMinerals`  
The same drills that produce `MetallicOre` and `Minerals` can also produce these at a much lower rate.  When combined in a Fabricator, `SpecializedParts` are made.  If OSE Workshop is installed, it can be used to fabricate more complicated parts in-situ with the Orbital or MK-V Workshop.

### Base Upkeep:  
###|:nut_and_bolt:`Machinery`|:recycle:`Recyclables`|:wrench:`SpecializedParts`|:package:`MaterialKits` 
Nearly all converters that MKS uses gradually consume `Machinery` (turning them into `Recyclables`), lowering their efficiency unless replenished.  In order to make more `Machinery` in-situ, you require `SpecializedParts` along with `Metals`/`Chemicals`/`Polymers`.  `SpecializedParts` in turn can be made from aforementioned `RareMetals` & `ExoticMinerals`, OR from processing `Recyclables` (aptly named, that).  Habitats and Life Support will also wear down over time, and need to be repaired using 'MaterialKits'.  `MaterialKits` are made by `Metals`/`Chemicals`/`Polymers` or disassembling parts.

### Nuclear Fuels:  
###:sparkle:`Uraninite`|:eight_spoked_asterisk:`EnrichedUranium`|:negative_squared_cross_mark:`DepletedFuel`|:clock11:`Plutonium-238`  
Obtain `Uraninite` with a Drill, and Centrifuge for `EnrichedUranium` at a 1:1 ratio. Consume 3 Units `EnrichedUranium` in the Reactor to produce large amounts of `ElectricCharge`, 2 Units `DepletedFuel`, and 1 Unit of `XenonGas`.  The `DepletedFuel` can the be used in a Breeder converter to obtain more `EnrichedUranium` at 50% efficiency.  In contrast to this open-loop system, `Plutonium-238` can only be packed in at the start of a mission, is consumed over time, and produces power based on its remaining amount.

### Extraplanetary Launchpads/OSE Workshops:  
If EPL is installed, 'MaterialKits' and 'SpecializedParts' replace other resources/pathways in the EPL production chain.  If OSE Workshop is installed, 'MaterialKits' can be made from `Ore` using that mod, and used to fabricate items in-situ with the Orbital or MK-V Workshop.


---
## <a name="modules" />New Modules

### Converters

A primary concept is the mod expanding use of vanilla KSP converters (Fuel into Electrical Charge) to produce a whole chain of materials and supplies from constituent materials.  The following parts have converters onboard: Mk-V Agriculture, Crusher, Power Pack, Smelter, and Workshop; OKS Aeroponics, Agriculture, Inflatable Workshop; Mk-III Fabricator, Nuke Processor, Refinery, and Sifter; MKS Aeroponics, and Power Distribution Unit.  An off-site spreadsheet of all converters is maintained [here](https://docs.google.com/spreadsheets/d/1CBh6OPvjKjI6SW3rmLt14mUWgv9FEbdCsMQ7PTXK7XU/edit?usp=sharing), and information is also available in each part's listing.

### Life Support Recyclers

When used with USI-LS, TAC-LS, or on its own, the proper modules can be used to reduce `Supplies` consumption for a number of Kerbals by a percentage, as long as they are fed with `ElectricCharge`.  The following modules have recycling components.  The Kerbitat is special in that it reduces `Supplies` consumption by an astounding 90%, but consumes water to do so.  These stack.  In a future update, Life Support will need 'ReplacementParts' to continue functioning.

Name            | Kerbals  |% Recycled 
----------------|----------|-----
MK-V Habitation |2         |25
MK-V 'Scout' Command Pod |2         |25
MK-V  Agriculture |2         |25
OKS Hab Ring |5         |25
OKS Agriculture |5         |25
UKS Aeroponics |5         |50
Stock MPL|5|70
UKS Pioneer |5         |75
UKS Kerbitat |5         |90*

###Habitats
Even if a Kerbal has all the requirements to live off Kerbin, it's still not Home.  In order to prevent them from getting homesick, you can station them (even briefly) in a well-built vessel designed for Habitation, and/or move them to a different vessel.  A Kerbal will count down its time in a single vessel against that vessel's Habitation rating, but this is reset each time it transfers to a different vessel - even if just stretching their legs in the rover and returning!  A Kerbal will also count down how long until they get homesick.  If they are away longer than the *BEST* Habitation rating they've ever seen, they will become homesick.  This value never resets until they return to Kerbin.  There is no limit to the effects of Hab Multipliers.

Name            | Habitation Rating (Kerbal-Months) |Hab Multiplier 
----------------|----------|-----
MK-V Habitation |3.75         |0
OKS Hab Ring |6.25       |0
PPD-10 Hitchhiker Storage Container|12.5|0
UKS Aeroponics |0         |1.25
Stock Cuopla|0|1.76
UKS Kerbitat |0         |3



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
Part with Crew Capacity X|X/4|X/10

### [[Logistics]]

It's hard to micromanage different resources across distinct base elements on a planet.  To that end, there are parts that allow you to automatically shuttle required resources between the places that need them, even if disconnected, so long as they are within a specific radius.  

### Planetary Logistics (entire surface)
Currently the only part to possess the Planetary Logistics Module is the UKS Inflatable Logistics Module (ILM).  This part allows the transfer of resources throughout the surface of a body.  Additionally, it has a range of 2km for interfacing with other ILM's for so-called 'proxy logistics' to balance between them.

#### Distribution Warehouses (2 km)  
_previously Proxy Logistics_  
Both the aforementioned UKS Inflatable Logistics Module, and the Mk-V Inflatable Storage Module have a Distributed Warehouse module to allow the transfer of resources between warehouses within 2km.  They will attempt to set each resource storage at a percentage that mirrors the overall percentage of capacity used. Think of them as your regional shipping center.

#### Resource Distributor (1 km)
Even without dedicated storage of their own, these parts can relay resources between parts within range, even if those parts are not set up to be warehouses.  Included are the Logistics Rover and MKS Pioneer.  Requires a pilot to operate.  The range means that it can theoretically connect two bases that are 2km apart if placed in the middle, or manage all resource storage in a 1000m circle. 

### Scavenging (150 m)
It doesn't take a genius to go to grab food from the Farm next door to prevent yourself from starving, and even Jebediah will be able to automatically pull resources from within a short range to where they need to go, even if it's a literal box of food.

#### Resource Warehouses
Any part that has this module will be used by a Distribution Warehouse in its attempt to balance resource inventories.  Parts included are: the aforementioned UKS Inflatable Logistics Module and Mk-V Inflatable Storage Module; MK-V Saddle Tank & Supplies Pack; MK-III Nuclear Processer and "Octagonal Landing Module"; OKS Inflatable Storage Module (ISM); UKS Integrated Mobile/Module Bases & Power Distribution Unit.

#### Power Coupling (2 km, or 500m with MK-V Power-Pack)
Any part with this module can automatically and wirelessly interface with your base's power network.  Note that the UKS Power Distribution Unit, MK-V Power-Pack, and Microwave Power Transceiver are the only parts which allow a Power Distribution Network to be created, and one is thus required for any such arrangement.  The range is also defined as originating from the Power Distributor.  Other Coupled parts include: MK-V 'Scout' Command Pod; Logistics Rover; MK-III Akademy, Fabricator, Nuclear Processer, Refiner, and Sifter; and MKS Aeroponics, Pioneer, and Kerbitat.  Stock parts updated to include this are the Fuel Cell Arrays.  

#### Repair (150 m)
Some vessels need to be repaired with ReplacementParts.  This is the range at which this happens.




---
## <a name="kolonies" />New Kolony Rewards and Bonuses
Building and maintaining a base can be an expensive and time-consuming prospect for many players, and the simple pride may not be enough reward.  To that end, off-world Kolonies will give the player periodic rewards of funds, rep, and science.  Additionally, an active base will gradually get bonuses to things like Drills, Converters, Greenhourses, and Habitation.  These will accrue in the background, but will not be rewarded until the base is actively focused on.

### Kolony Rewards
While on a (non-Kerbin) base, each Kerbal will perform research into specific areas: Scientists will research Botany and yield Science, Pilots will research Kolonization and yield Reputation, and Engineers will research Geology and yield Funds.  These rewards are directly proportional to the number of Kerbals you have with each respective profession, and are modified by the location.

It takes 1 Scientist 200,000 seconds (9d, 1h, ~33m) to research 1 Botany, worth 1 Science.  
It takes 1 Pilot 100,000 seconds (4d, 3h, ~47m) to research 1 Kolonization, worth 1 Reputation.  
It takes 1 Engineer 40 seconds to research 1 Geology, worth 1 Fund.  
Orbital bases take 10x as long to perform research.  
All research is multiplied by the Location's Science Reward Modifier.  

### Kolony Bonuses
As Kerbals get more used to living away from Kerbal, they get better at running their new home.  The more research you do on each of the three topics, the more bonus you get to specific aspects of the base.  This bonus is always equal to the square root of the total research performed on the plant/moon, then divided by 10,000.  The specific bonuses are improved Habitability (Kolonization), and improved Drill efficiency (Geology).  
Additionally, all bases on an colonized planet or moon will receive an Planetary efficiency bonus to all their converters based on the their Kolonization research if a Pilot is present, their Botany research if no pilots are present but a Scientist is, or their Geology research if only Engineers are present.  This will also apply to new bases, and is calculated the same as above.

For Example: a Single Engineer on a Munar Base (2x Science Recovery Bonus) for 30 days would research (30d / 40s * 2 = ) 32,400 Geology.  The square root of this is 180, and dividing out by 10,000 yields a Drill Efficiency Bonus of 0.018, or 1.8%.


---
## <a name="techCTT" />Technology Unlock for Community Tech Tree 2.4
Note that this only lists parts included in the MKS release; USI Life-Support Parts are all unlocked prior to Tier 4.

###Tier 4
- **Advanced Exploration**: Mk-III "UKS Training Akademy"  
- **Specialized Construction**: Mk-III "Industrial Regolith Sifter", Mk-II "UKS Power Distribution Unit", "UKS Orbital Workshop"

###Tier 5
- **Logistics**: "UKS Inflatable Logistics Module (ILM)", OKS Inflatable Storage Module (ISM)

###Tier 6

- **Short Term Habitation**: Mk-V 'Ranger' Modules, Kerbtrail Colony Tube(s), UKS Anchor/Ball Hubs  
- **Advanced Science Tech**: Portable Strip Miner*, Industrial Strip Miner, MEU 250/500/750 Drills  
*= Confirmed by RoverDude to be a mistake, will be moved lower in next release.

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

---
## <a name="tech" />Technology Unlock for Stock KSP Tech Tree

###Tier 3
- **Advanced Construction**: Mk-V 'Ranger' Series, MK-III Octagonal Landing Module; UKS Integrated Mobile/Module Base, Inflatable Logistics Module, and Pioneer Module; OKS Agriculture, Habitation Ring, Inflatable Storage Module, Inflatable Workspace, and Pioneer Module; Various Colony Tube and Hub parts, Planetary Survey Camera, ScanOMatic Soil Sample System

###Tier 4
- **Advanced Exploration**: Mk-III "UKS Training Akademy"  
- **Specialized Construction**: Mk-III "UKS Industrial Regolith Sifter", "UKS Mobile Refinery", "UKS Nuclear Fuel Processor"; Mk-II "UKS Kerbitat"s, "UKS Power Distribution Unit", "UKS Aeroponics Module"s; "UKS Orbital Workshop", UKS Mobile Launch Platform, UKS Orbital Shipyard

###Tier 5
- **Advanced MetalWorks**: Mk-III "UKS Fabrication Module"

###Tier 6
- **Advanced Science Tech**: Portable Strip Miner*, Industrial Strip Miner, MEU 250/500/750 Drills  
*= Confirmed by RoverDude to be a mistake, will be moved lower in next release.


