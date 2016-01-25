* [Resource Conversion Flowcharts](#conversion)
    * [Life Support](#conversion-ls)
    * [Fuel Refining](#conversion-fuel)
    * [Refining](#conversion-ref)
    * [Fabrication](#conversion-fab)

---

## <a name="conversion" />Resource Conversion Flowcharts
Resource conversion is accomplished through a variety of [[UKS MK-II|MK II – Life Support]], [[UKS MK-III|MK-III – Refining-and-Manufacturing]], and [[UKS MK-V|MK V – Exploration]] modules. Details of each module can be found on the respective pages. 

The diagrams below cover the _economic efficiency_ of UKS. Economic efficiency is the ratio of how one resource gets converted into another resource. For a more detailed explanation of all UKS efficiencies, see the [[Efficiency and Load|Efficiency-and-Load]] page.

### <a name="conversion-ls" />Life Support
See the [[Life Support|Life-Support]] page for a more detailed explanation on life support. 

###Resource Flow as of USI-LS 0.32.0 and UKS 0.32.0 (January 2015)###

![New Supply Chart courtesy of GrandByte posted to UKS forum thread.](http://i.imgur.com/CzXXfIU.png)

It is not possible as of USI-LS 0.3.3 / UKS 0.32.2 to generate fertilizer in-situ but RoverDude has promised that a future update will include parts for this.

***

###Resource Flow as of USI-LS 0.1.2 and UKS 0.31.4###
![Old Life Support Chart](https://www.dropbox.com/s/ld3ktezzsh7bjrg/Prod_LifeSupport.png?dl=1)

### <a name="conversion-fuel" />Fuel Refining
The UKS Fuel Refinery handles off-world conversion of `Water` into `LiquidFuel`, `Oxidizer`, `Monopropellant`, and `LqdHydrogen`. It also handles conversion of `Uraninite` into `EnrichedUranium` and has a breeder reactor for the conversion of `DepletedUranium` into `EnrichedUranium`. `DepletedUranium` is a byproduct of the [[Power Distribution Unit|MK II – Life Support#pdu]], as is `XenonGas`. The breeder reactor has an economic efficiency of 33%, allowing an initial supply of `EnrichedUranium` to be extended by 50%.

![Fuel Refining](https://www.dropbox.com/s/ihqsd9oi4saeuf5/Prod_FuelRefinery.png?dl=1)

### <a name="conversion-ref" />Refining
The UKS Mobile Refinery converts `Substrate` into `Polymers`, `MetallicOre` into `Metals` with a small amount of `RareMetals` as a byproduct, and `Minerals` into `Chemicals` with a small amount of `ExoticMinerals` as a byproduct. `RareMetals` and `ExoticMinerals` currently have no production utility but are of high value and can be quite profitable if recovered at KSC. The refining supply chain primarily exists to support the fabrication chain.

![Refining](https://www.dropbox.com/s/qjafvpwqeysxk0s/Prod_Refinery.png?dl=1)

### <a name="conversion-fab" />Fabrication
The UKS Fabrication Module converts equal quantities of `Polymers`, `Metals`, and `Chemicals` into `Machinery` which is consumed in small quantities by nearly all UKS converters. The fabricator can also be used to produce `RocketParts`. If [Extraplanetary Launchpads](http://forum.kerbalspaceprogram.com/threads/59545) is installed, `RocketParts` can be used by the UKS Mobile Launch Platform or UKS Orbital Shipyard to construct vessels off-world. 

Additionally, the Recycler can convert `Recyclables`, produced in small quantities by nearly all UKS converters, or by having an engineer scrap parts, back into `Polymers`, `Metals`, and `Chemicals`. The Recycler has a 75% efficiency rate. There is currently no fully closed loop cycle without some form of ongoing resource extraction. Surface access to `Substrate`, `MetallicOre`, and `Minerals` is required for self-sustaining colonies.

![Fabrication](https://www.dropbox.com/s/2f2amhlem6pbp6h/Prod_Fabrication.png?dl=1)