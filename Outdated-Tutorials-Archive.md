This page will serve as the repository for outdated Tutorials to clean up the Wiki as new code is pushed that make old guides inaccurate or unhelpful.


#One Kerbal
## One Kerbal

* [USI LS](#usi-ls)
* [TAC LS](#tac-ls)

---
## <a name="usi-ls" />USI Life Support
This is based on [USI Life Support](http://forum.kerbalspaceprogram.com/threads/116790) version 0.3.9 for KSP 1.0.5.

The bold values are produced by 1 Kerbal. The negative values are consumed by 1 Kerbal.

Resource | Units / Second | Units / Day (6h)
---------|-----------------|-----------------
`Mulch` | **0.00075** | **16.2**
`Supplies` | -0.00075 | -16.2
`ElectricCharge`]] | -0.01 | -216

---
## <a name="tac-ls" />TAC Life Support
This is based on [TAC Life Support](http://forum.kerbalspaceprogram.com/threads/40667) version 0.11.1.20. for KSP 1.0.2.

The bold values are produced by 1 Kerbal. The negative values are consumed by 1 Kerbal.

Resource | Units / Day (6h)
---------|-----------------
CarbonDioxide| **31,971**
Waste | **0,033**
WasteWater| **0,308**
Food| -0,366
Oxygen| -37,012
Water | -0,242
ElectricCharge| -306

# Resource Flow as of USI-LS 0.1.2 and UKS 0.31.4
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
