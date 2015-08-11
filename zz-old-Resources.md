# Resource Acquisition and Conversion

_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_

* [Overview](#overview)
* [Resources](#resources)
    * [USI-LS Resources](#resources-usils)
    * [UKS Resources](#resources-uks)
* [Resource Detection and Extraction](#extraction)
    * [MK-V Regolith Sifter](#mkv_sifter)
    * [MEU-500 Drill](#mks_drill_01)
    * [MEU-750 Drill](#mks_drill_02)
* [Resource Conversion](#conversion)
    * [Life Support](#conversion-ls)
    * [Fuel](#conversion-fuel)
    * [Refining](#conversion-ref)
    * [Fabrication](#conversion-fab)

---
## <a name="overview" />Overview
KSP includes a number of stock resources that players should be familiar with: `ElectricCharge`, `LiquidFuel`, `Oxidizer`, `Monopropellant`, `XenonGas`. `IntakeAir` is a special type of resource which cannot be stored but must be present for air-breathing engines to operate. Until KSP 1.0, resources could only be acquired in a stock game by building them into a vessel at KSC. KSP 1.0 introduces a new resource `Ore` as well as the ability to extract resources while away from KSC and use them for other purposes, generally called _In Situ Resource Utilization_ (ISRU). KSP stock resource extraction and conversion is not covered here, but is covered on the [KSP Wiki] (http://wiki.kerbalspaceprogram.com/wiki/Ore).

USI Kolonization Systems (UKS) and [USI Life Support (USI-LS)](http://forum.kerbalspaceprogram.com/threads/116790) add a number of additional resources that can be used to simulate everything from life support to permitting construction of vessels off-world. Fully operational colonies will require a number of different vessel modules with operational converters forming significant supply chains to manage. These can be easily built up in stages allowing for a sense of progression within the game. Life support resources are covered in a [[separate life support page|Life-Support]]. Life support is optional, as is the type of life support players wish to use. 

Two other USI modules add additional resources and accompanying parts:
* Karbonite (Adds Karbonite)
* KarbonitePlus (Adds Karborundum)

These will be covered separately, but the principles here apply to them as well.

---
## <a name="resources" />UKS Resources
UKS relies on the Community Resource Pack to define a set of shared resources with common properties allowing additional KSP mods to extend play without having to introduce incompatible resource types.

---
## <a name="resources-usils" />USI-LS Resources
These are provided by USI Life Support (version 0.1.5)

Resource                                               | Density    | Cost      | Flow Mode      | Transfer
-------------------------------------------------------|------------|-----------|----------------|---------
<a name="res-supplies" />       Supplies               | 0.001      |  15.0     | ALL_VESSEL     | PUMP
<a name="res-mulch" />          Mulch                  | 0.001      |   2.5     | ALL_VESSEL     | PUMP
<a name="res-fertilizer" />     **Fertilizer**         | 0.001      |   5.0     | ALL_VESSEL     | PUMP

## <a name="resources-uks" />UKS Resources
These are provided by USI Kolonization Systems (version 0.30.4)

Resource                                               | Density    | Cost      | Flow Mode      | Transfer
-------------------------------------------------------|------------|-----------|----------------|---------
<a name="res-water" />            _Water_              | 0.001      |   0.0008  | ALL_VESSEL     | PUMP
<a name="res-substrate" />        _Substrate_          | 0.0016     |   0.3     | ALL_VESSEL     | PUMP
<a name="res-metallicore" />      _MetallicOre_        | 0.0055     |   1.76    | ALL_VESSEL     | PUMP
<a name="res-minerals" />         _Minerals_           | 0.0027     |   0.8     | ALL_VESSEL     | PUMP
<a name="res-uraninite" />        _Uraninite_          | 0.0075     |   0.7     | ALL_VESSEL     | PUMP
<a name="res-organics" />         Organics             | 0.001      |   0.5     | ALL_VESSEL     | PUMP
<a name="res-polymers" />         Polymers             | 0.00104    |   8.0     | ALL_VESSEL     | PUMP
<a name="res-metals" />           Metals               | 0.0078     |  14.24    | ALL_VESSEL     | PUMP
<a name="res-chemicals" />        Chemicals            | 0.0025     |  16.0     | ALL_VESSEL     | PUMP
<a name="res-specializedparts" /> **SpecializedParts** | 0.00378    |  32.0     | ALL_VESSEL     | PUMP
<a name="res-lqdhyrdogen" />      LqdHydrogen          | 0.00007085 |   0.03675 | STACK_PRIORITY | PUMP
<a name="res-enricheduranium" />  EnrichedUranium      | 0.01097    | 865.0     | NO_FLOW        | NONE
<a name="res-raremetals" />       RareMetals           | 0.0078     | 140.0     | ALL_VESSEL     | PUMP
<a name="res-exoticminerals" />   ExoticMinerals       | 0.0025     | 160.0     | ALL_VESSEL     | PUMP
<a name="res-depleteduranium" />  DepletedUranium      | 0.01097    |   0.0     | NO_FLOW        | NONE
<a name="res-recyclables" />      Recyclables          | 0.00378    |   7.0     | ALL_VESSEL     | PUMP
<a name="res-machinery" />        Machinery            | 0.00378    |  15.8     | ALL_VESSEL     | PUMP
<a name="res-rocketparts" />      RocketParts          | 0.0025     |   1.5     | ALL_VESSEL     | PUMP

Every resource type has a _density_. A ship that brings a given volume of `MetallicOre` to orbit for processing expecting to return a comparable volume of `Metals` should be prepared to carry 40% more payload mass due to the higher density of `Metals` over `MetallicOre`. 

Every resource also has a _cost_. This is automatically calculated into the cost of the part when designing ships at KSC and players should pay close attention to whether the storage containers they intend to fill off-world are coming pre-filled at KSC. Using the tweakable menu to empty the storage container not only saves money but also launch weight. Cost is also calculated into the recovery cost of a vessel being returned to KSC and an appropriate mechanism for earning money in mid- to late-game is to extract and convert valuable resources off-world and return them to KSC.

_Flow Mode_ determines how resources move about your vessel. STACK_PRIORITY_SEARCH is how `LiquidFuel` and `Oxidizer` flow, though fuel pipes across non-crossfeed parts, and from the farthest to the nearest reachable tanks. ALL_VESSEL resources can be reached from any connected part, pipes not needed. NO_FLOW resources cannot be automatically transferred within the vessel, but can be manually transferred by an Engineer. _Transfer_ indicates how the resources flow, via pump in all cases for resources that can flow internally. 

---
## <a name="extraction" />Resource Detection and Extraction
Certain resources can be extracted from the environment (those in italics in the above table). Others can be produced by converting them from other resources. A few can only be produced at KSC and must be transported (those in bold in the table above).

The stock [M700 Survey Scanner] (http://wiki.kerbalspaceprogram.com/wiki/M700_Survey_Scanner) and [M4435 Narrow-Band Scanner] (http://wiki.kerbalspaceprogram.com/wiki/M4435_Narrow-Band_Scanner) can locate surface resources and concentrations in the same manner as for `Ore` and display them as an overlay on the map. Select the scanner on the vessel and cycle through which resource to display. It will offer every resource it is capable of scanning for. UKS also supports [SCANsat] (http://forum.kerbalspaceprogram.com/threads/80369) which offers a more immersive resource scanning experience and more detailed mapping options.

Resources can be found in atmosphere (A), in water (W), in the crust (C), and in space (S). Resources are biome-specific, and some biomes may not contain certain resources. Further, the concentration of resources varies within each biome and will change with each save game. Some locations will have higher concentrations of each resource than other locations. This will affect the rate of resource extraction. 

This is accurate as of Community Resource Pack (version 0.4.3)

Resource      | Biome                | Frequency   | Quantity
--------------|----------------------|-------------|--------------
Water         | Kerbin Crust         | 100%        | <50
Water         | Kerbin Water         | 100%        | 90
Water         | Kerbin Atmosphere    | 100%        | 1-20
Water         | Laythe Crust         | 100%        | <50
Water         | Laythe Water         | 100%        | 10-90
Water         | Laythe Atmosphere    | 100%        | 1-20
Water         | Duna Poles           | 100%        | 5-20
Water         | Global Crust         | 20%         | <10
Water         | Global Water         | 20%         | <50
Water         | Global Atmosphere    | 20%         | <50
Water         | Global Space (0.2km-2km of body) | 20%         | <0.5
Substrate     | Kerbin Crust         | 100%        | < 10
Substrate     | Global Crust         | 70%         | < 10
MetallicOre   | Kerbin Crust         | 100%        | < 10
MetallicOre   | Global Crust         | 70%         | < 10
Minerals      | Kerbin Crust         | 100%        | < 10
Minerals      | Global Crust         | 70%         | < 10
Uraninite     | Kerbin Crust         | 100%        | < 10
Uraninite     | Global Crust         | 70%         | < 10
_There are no resources on Jool. Global also applies to asteroids._

Three drills are provided for the extraction of UKS resources:

### <a name="mkv_sifter" />MK-V Regolith Sifter [Minerals/MetallicOre/Substrate/Water]
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation

The MK-V Regolith Sifter is a low-efficiency excavator for `Minerals`, `MetallicOre`, `Substrate`, and `Water`. It can only be used by a scientist and only works with surface concentrations of 2.5% or higher. The extraction rate is a function of the resource concentration at that location. Extraction will consume `ElectricCharge` and will continue even when the vessel is out of focus and under warp. 

### <a name="mks_drill_01" />MEU-500 Drill [MetallicOre/Substrate/Uraninite]
* Stock unlock: Tier 7 Advanced Science Technology; CTT unlock: Tier 7 Advanced Science Technology

The MEU-500 pulse drill can be used to excavate `MetallicOre`, `Uraninite`, and `Substrate` from planetary surfaces. The extraction rate is a function of the resource concentration at that location. Extraction will consume `ElectricCharge` and will continue even when the vessel is out of focus and under warp. 

### <a name="mks_drill_02" />MEU-750 Drill [Water/Minerals]
* Stock unlock: Tier 7 Advanced Science Technology; CTT unlock: Tier 7 Advanced Science Technology

The MEU-750 pulse drill can be used to excavate `Water` and `Minerals` from planetary surfaces. As with the MEU-500, the extraction rate is a function of the resource concentration at that location. Extraction will consume `ElectricCharge` and will continue even when the vessel is out of focus and under warp.

Ensure that there is sufficient storage for extracted resources. 

---
## <a name="conversion" />Resource Conversion
Resource conversion is accomplished through a variety of [[UKS MK-II|MK II – Life Support]], [[UKS MK-III|MK-III – Refining-and-Manufacturing]], and [[UKS MK-V|MK V – Exploration]] modules. Details of each module can be found on the respective pages. 

There are two types of efficiency in a UKS system. One is _economic efficiency_. _Economic efficiency_ is the ratio of how one resource gets converted into another resource. There is also a _workload efficiency_ which is what governs the throughput of the conversion. _Workload efficiency_ is covered in detail on the [[Efficiency and Load|Efficiency-and-Load]] page. The diagrams below cover the _economic efficiency_ of UKS. 

### <a name="conversion-ls" />Life Support
See the [[Life Support page|Life-Support]] for a more detailed explanation of life support. 

![Life Support Production](https://www.dropbox.com/s/es0zlr3q0y1stnx/life-support-graph.svg?dl=1)

### <a name="conversion-fuel" />Fuel
The UKS Fuel Refinery handles off-world conversion of `Water` into `LiquidFuel`, `Oxidizer`, and `Monopropellant`. It also handles conversion of `Uraninite` into `EnrichedUranium` and has a breeder reactor for the conversion of `DepletedUranium` into `EnrichedUranium`. `DepletedUranium` is a byproduct of the [[Power Distribution Unit|MK II – Life Support#pdu]] as is `XenonGas`. The breeder reactor has an economic efficiency of 33%, allowing an initial supply of `EnrichedUranium` to be extended by ⅓.

![Life Support Production](https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_fuel_refinery.svg)

### <a name="conversion-ref" />Refining
The UKS Mobile Refinery converts `Substrate` into `Polymers`, `MetallicOre` into `Metals` with a small amount of `RareMetals` as a byproduct, and `Minerals` into `Chemicals` with a small amount of `ExoticMinerals` as a byproduct. `RareMetals` and `ExoticMinerals` currently have no production utility but are of high value and can be quite profitable if recovered at KSC. The refining supply chain primarily exists to support the fabrication chain.

![Refinery Production](https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_refinery.svg)

### <a name="conversion-fab" />Fabrication
The UKS Fabrication Module converts equal quantities of `Polymers`, `Metals`, and `Chemicals` into `Machinery` which is consumed in small quantities by nearly all UKS converters, or into `RocketParts`. If [Extraplanetary Launchpads] (http://forum.kerbalspaceprogram.com/threads/59545) mod is installed, `RocketParts` can be used by the UKS Mobile Launch Platform or UKS Orbital Shipyard to construct vessels off-world. 

Additionally, the Recycler can convert `Recyclables`, produced in small quantities by nearly all UKS converters, or by having an engineer scrap parts, back into `Polymers`, `Metals`, and `Chemicals`. The Recycler has a 75% efficiency rate. There is currently no fully closed loop cycle without some form of ongoing resource extraction. Surface access to `Substrate`, `MetallicOre`, and `Minerals` is required for self-sustaining colonies.

![Fabrication Production](https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_fabrication.svg)