_This is accurate as of [USI Kolonization Systems (MKS)](https://github.com/UmbraSpaceIndustries/MKS/releases) version 1.4.1_

The Tundra series contains larger, more permanent parts, that can be used for planetary or orbital stations.  Many of the components come in both a 2.5m and 3.75m configuration.

The parts can be found in the VAB and SPH in several locations:

* [Kolonization](#kolonization)
* [Manufacturing](#manufacturing)

![Kerbitat - 2.5m](https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/MKSWikiPics/TundraModules/kerbitat2.5.png)

Many of the Tundra parts are modules that have the same form factor. The only external differences are the number and image shown on the side, and some come in more than one size. Each module provides specific services and some can be configured to perform different operations. They can be connected sing the various hubs and stands, as shown in these examples:

![MultiHub - Duna Example](https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/base%20examples/multihub%20duna-2.5.png)
![MultiHub – 2.5 to 3.75 Example](https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/base%20examples/multitruss2.5-3.75.png)

---

# Kolonization

These are the primary parts that are used on most bases, supporting the key MKS goals and allowing parts to be connected. They are found in the Kolonization tab in the VAB and SPH.

## MKS Tundra Trusses

> A tube suitable for connecting various MKS modules.  Attachment styles include 'Ranger' style doughnut connectors, standard 1.25m nodes, and flush mounts suitable for linking trusses together, or attaching to larger surfaces.

Two variants of the truss are provided. The larger MultiTruss has two connection points on each side while the smaller MiniTruss has a single attachment point on each side.

Note that as of KSP release 1.10, MKS uses the stock welding capabilities to attach items.

Part          | Variant    | Cost  | Mass (T) |
:------------:|:-----------|------:|:--------:|
![multitruss] | MultiTruss | 500   | 0.50     |
![minitruss]  | MiniTruss  | 500   | 0.25     |

## MKS Tundra Adapters

>Two endcap adapters are provided for merging modules of different sizes.  These are used for aesthethic purposes, not functional.

Part             | Size  | Cost | Mass (T) |
:---------------:|------:|-----:|:--------:|
![2.5m-end-cap]  |  2.5m | 500  | 0.1      |
![3.75m-end-cap] | 3.75m | 500  | 0.2      |

## MKS Tundra 2.5m Hubs

>When you have to branch your base out, use this hub to link trusses and other modules.  Suitable for Tundra-250 modules and other base components.

Part        | Variant | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:----------:|:--------|:-----:|-------:|:--------:|--------:|:--------:|:-------------------|
![2.5m-hub] | Full    | 2.5m  | 1,500  | 0.406    | 0.6/min | 1        | `ElectricCharge`   |
![shorthub] | Short   | 2.5m  | 1,500  | 0.406    | 0.6/min | 1        | `ElectricCharge`   |

## MKS Tundra Agriculture Modules

>The MKS Tundra Agriculture module can be configured as an Agroponics Unit, Cultivator, or Agricultural unit, allowing a variety of configurations to produce supplies and/or organics. 

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:-----:|------:|-------:|---------:|:-------:|:--------:|:-------------------|
![t22] | 2.5m  |  8,000 | 3.1700   | 0.6/min | 2        | `ElectricCharge`, `Machinery`, `Organics` |
![t39] | 3.75m | 13,600 | 3.3379   | 0.6/min | 4        | `ElectricCharge`, `Machinery`, `Organics` |

## MKS Tundra Airlocks

>There are two airlocks provided:  The larger can be thought of as a separate docking module, complete with waiting area for four Kerbals.  The smaller (mini) version is a simple in-and-out affair for one Kerbal at a time.

Part              |Variant         | Cost  | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:----------------:|:---------------|------:|---------:|--------:|:--------:|:-------------------|
![tundra-airlock] | Airlock        | 1,500 | 0.124    | 0.6/min | 4        | `ElectricCharge`   |
![mini-airlock]   | Airlock (Mini) | 1,500 | 0.105    | 0.0/min | 1        | `ElectricCharge`   |

## MKS Tundra Colonization Modules

> Designed for longer term settlements, this advanced Colonization Module provides ample room and amenities for long term habitation.

The 3.75m Module can enable 'Kolony Growth'.  This will generate a new Kerbal every 450 days so long as the module is active, you have crew capacity, and have at least one male and one female kerbal in your base.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:-----:|------:|-------:|---------:|--------:|:--------:|:-------------------|
![t27] | 2.5m  |  7,000 | 3.812    | 0.6/min | 2        | `ElectricCharge`   |
![t42] | 3.75m | 21,000 | 11.436   | 1.7/min | 6        | `ElectricCharge`   |

## MKS Tundra Expandable Habitats

> An expandable module that can be configured as agricultural space or living space.

There are two sizes of the Expandable Habitats, 2.75m and 4.25m, which represent their expanded sizes.  These equate to 2.5m and 3.75m launch sizes, respectively. These modules can only be expanded by a Kerbal on EVA when sufficient `ElectricCharge` and `MaterialKits` are present.

Part             | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources            | `EC` and `MK` Required to Expand |
:---------------:|------:|-------:|---------:|--------:|:--------:|:------------------------------|:-----------:|
![2.5m-habitat]  | 2.75m | 17,750 | 1.8939   | 0.6/min | -        | `ElectricCharge`, `Machinery` | 100 / 1,000 |
![3.75m-habitat] | 4.25m | 24,250 | 2.2439   | 0.6/min | -        | `ElectricCharge`, `Machinery` | 500 / 8,000 |

## MKS Tundra Habitation Ring

>All of the comforts of home in a convenient, expandable package.  Not for use as a bouncy castle.  Can be configured as agricultural space or living space.

This module can only be expanded by a Kerbal on EVA when sufficient `ElectricCharge` and `MaterialKits` are present.

Part        | Cost    | Mass (T) | Storable Resources            |  `EC` and `MK` Required to Expand. |
:----------:|--------:|---------:|:------------------------------|:---------------:|
![hab-ring] | 100,000 | 7.0788   | `ElectricCharge`, `Machinery` |  4,000 / 46,000 |

## MKS Tundra Inflatable Storage Module (ISM)

>An expandable module that can be configured to store a variety of resources.

Part           | Cost    | Mass (T) |
:-------------:|--------:|---------:|
_Need Picture_ |  10,000 | 0.75     |

There are multiple configurations for the ISM, each with a different set and ratio of resources, as shown below. The numbers are the storage(t) when the ISM is deflated. Multiply by 1,000 for the inflated numbers.

Resources |
:---------|
`Silicates`(55), `Silicon`(11) |
`Substrate`(55), `Polymers`(11) |
`ExoticMinerals`(11.5), `RefinedExotics`(11.5), `Chemicals`(34.5), `RareMetals`(11.5) |
`Hydrates`(46), `Water`(23) |
`Karbonite`(55), `Water`(11) |
`Ore`(5), `Water`(11) |
`Minerals`(55), `Chemicals`(11) |
`Gypsum`(46), `Fertilizer`(23) |
`Minerals`(55), `Fertilizer`(11) |
`MetallicOre`(55), `Metals`(11) |
`Ore`(55), `Oxidizer`(6.5), `LiquidFuel`(5) |
`Ore`(55), `LiquidFuel`(11) |
`Ore`(55), `Monopropellant`(11) |
`RefinedExotics`(4.4), `Sp`(21.9), `Silicon`(43.8) |
`Metals`(14), `MaterialKits`(35), `Chemicals`(7), `Polymers`(14) |
`Substrate`(30), `Fertilizer`(1), `Organics`(8.6), `Water`(30.6) |
`Ore`(32), `Fertilizer`(1), `Organics`(5.8), `Water`(32) |
`Organics`(21), `ColonySupplies`(35), `MaterialKits`(7), `Sp`(7) |
`Sp`(7), `Machinery`(35), `MaterialKits`(28) |
`Recyclables`(35), `Chemicals`(7), `Polymers`(7), `Metals`(7) |
`Mulch`(31), `Supplies`(35), `Fertilizer`(3.5) |
`Substrate`(7), `Supplies`(7.8), `Fertilizer`(1), `Water`(78) |
`Dirt`(34.2), `Supplies`(1.4), `Fertilizer`(1), `Water`(34.2) |

## MKS Tundra Kerbitats

>The MKS Kerbitat crew support module can be configured as a life support recycler, crew quarters, or outfitted with comfort and exercise features to make your Kerbal more comfortable.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:-----:|------:|-------:|---------:|--------:|:--------:|:-------------------|
![t24] | 2.5m  |  8,000 | 7.462    | 0.6/min | 2        | `ElectricCharge`   |
![t38] | 3.75m | 13,600 | 9.104    | 0.6/min | 4        | `ElectricCharge`   |

## MKS Tundra Medical Bay

>When mishaps befall your Kerbals, or when Kerbals become homesick, simply transfer them into the medical bay, and any scientist on your crew can help them become happy and healthy again.  Only works on Kerbals inside of the module, consumes ColonySupplies.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:-----:|------:|-------:|---------:|--------:|:--------:|:-------------------|
![t50] | 2.5m  |  7,000 | 4.624    | 0.6/min | 4        | `ElectricCharge`   |
![t50] | 3.75m | 21,000 | 14.624   | 1.7/min | 4        | `ElectricCharge`   |

## MKS Tundra MultiHub

> The Multi-Hub features attachment points at heights suitable at MKS 'Ranger', 'Tundra' (both 250 and 375) &'Duna' product lines. 

Part        | Size | Cost  | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:----------:|-----:|------:|:--------:|--------:|:--------:|:-------------------|
![multihub] | 2.5m | 1,500 | 0.506    | 0.6/min | 1        | `ElectricCharge`   |

## MKS Tundra Pioneer - Logistics Module

> Designed to be one of the first parts of a long term colony, the Pioneer module features local logistics capabilities, basic training facilities, recycling facilities for life support, KerbNet access, and survey station capabilities for off-world construction.  Includes Logistics functionality that allows the vessel (and the resource warehouses attached directly to it) to participate in planetary logistics, taking or storing resources in planetary stockpiles.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:-----:|------:|-------:|---------:|--------:|:--------:|:-------------------|
![t26] | 2.5m  | 24,000 | 2.924    | 0.6/min | 2        | `ElectricCharge`, `Machinery` |

## MKS Tundra Power Distribution Unit

> This module is outfitted to provide long range power distribution, including large battery stores, and a small nuclear power plant.  Radiators not included.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:-----:|------:|-------:|---------:|--------:|:--------:|:-------------------|
![t23] | 2.5m  | 30,000 | 6.8564   | 0.6/min | 2        | `ElectricCharge`, `EnrichedUranium` |

## MKS Tundra Training Akademy

>A field training center for training your Kerbonauts.  When training is conducted, attendees will gain experience based on the instructors present, and in their chosen field.  Up to one star when used on Kerbin, two stars while in orbit, and three stars if training takes place landed on another planet or moon.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:-----:|------:|-------:|---------:|--------:|:--------:|:-------------------|
![t40] | 3.75m | 13,600 | 6.372    | 1.7/min | 12       | `ElectricCharge`   |

## MKS Tundra NodeHelper

> When working with parts that have dynamic nodes, such as the MKS Tundra model, use this node to 'block' nodes that may be improperly selected during construction.  Remove once done.

Cost  | Mass (T) |
-----:|:--------:|
200   | 0.05     |

---

# Manufacturing

These parts support the operations of the primary Tundra parts and are found under the Manufacturing tab.

## MKS Tundra Agriculture Support Module

>The Agricultural Support Module is designed to support off-world farming on an industrial scale, with three configurable bays that can be set up for fertilizer generation or water extraction from a variety of materials.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:-----:|------:|-------:|---------:|--------:|:--------:|:-------------------|
![t32] | 3.75m | 55,620 | 3.473    | 1.7/min | 4        | `ElectricCharge`, `Machinery` |

## MKS Tundra Assembly Plant

>An off-world manufacturing facility, capable of creating a variety of finished goods.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources            |
:-----:|------:|-------:|---------:|--------:|:--------:|:------------------------------|
![t34] | 3.75m | 55,620 | 3.477    | 1.7/min | 4        | `ElectricCharge`, `Machinery` |

## MKS Tundra Industrial Refinery

> A large refinery designed to support off-world resource exploitation on an industrial scale, with three configurable bays that can be set up to refine a variety of resources into useful products.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources            |
:-----:|------:|-------:|---------:|--------:|:--------:|:------------------------------|
![t33] | 3.75m | 55,620 | 3.422    | 1.7/min | 4        | `ElectricCharge`, `Machinery` |

## MKS Tundra Industrial Regolith Sifter

> Designed to take in vast amounts of dirt and extract it's useful contents, this industrial sifter redefines the meaning of 'Resource Exploitation'

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources            |
:-----:|------:|-------:|---------:|--------:|:--------:|:------------------------------|
![t37] | 3.75m | 56,410 | 3.27     | 1.7/min | 4        | `ElectricCharge`, `Machinery` |

## MKS Tundra Mobile Workshop

>This workshop module is suitable for small-scale fabrication. Can also help increase efficiency when combined with a larger MKS Fabrication Module.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources            |
:-----:|------:|-------:|---------:|--------:|:--------:|:------------------------------|
![t28] | 2.5m  | 26,200 | 1.411    | 0.6/min | 2        | `ElectricCharge`, `Machinery`, `MaterialKits` |

## MKS Tundra Nuclear Fuel Plant

> Processing plant for nuclear fuel production and refinement.  The centrifuge processes Uraninite using machines spinning really fast and produces EnrichedUranium.  DepletedFuel can also be reprocessed with USI Breeder technology, coaxing out every bit of `EnrichedUranium` left in the fuel. Suitable for interplanetary operations, spacecraft, stations, and surface bases (radiators not included.) Centrifuge not suitable for Kerbal entertainment purposes.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:-----:|------:|-------:|---------:|--------:|:--------:|:-------------------|
![t36] | 3.75m | 93,600 | 3.413    | 1.7/min | 4        | `ElectricCharge`, `Machinery` |

## MKS Tundra Recycling Module

> A large, mobile recycling plant that can take broken parts and other recyclables, and reclaim a portion of their raw materials.

Part # | Size  | Cost   | Mass (T) | Reqd EC | Max Crew | Storable Resources |
:-----:|------:|-------:|---------:|--------:|:--------:|:-------------------|
![t35] | 3.75m | 56,410 | 3.229    | 1.7/min | 4        | `ElectricCharge`, `Machinery` |


<!--- Image Resources -->
[2.5m-end-cap]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/tundra%20connectinos/250cap.png
[3.75m-end-cap]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/tundra%20connectinos/375cap.png
[mini-airlock]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/tundra%20connectinos/miniairlock.png
[tundra-airlock]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/tundra%20connectinos/airlock.png
[2.5m-hub]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/tundra%20connectinos/hub250.png
[shorthub]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/tundra%20connectinos/Shorthub.png
[minitruss]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/tundra%20connectinos/minitruss.png
[multitruss]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/tundra%20connectinos/multitruss.png
[multihub]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/tundra%20connectinos/multihub.png
[2.5m-habitat]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/TundraInflatHabs/TundraHab2.5mExt.png
[3.75m-habitat]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/TundraInflatHabs/TundraHab3.75mExt.png
[hab-ring]: https://raw.githubusercontent.com/dboi88/USI-MKS-KSPedia/master/MKS%20KSPedia/Assets/Pages/TundraInflatHabs/TundraHabRingExt.png

[t22]: https://i.imgur.com/zdp92Ox.png
[t23]: https://i.imgur.com/rVYpEd6.png
[t24]: https://i.imgur.com/a3NMyNN.png
[t25]: https://i.imgur.com/OxT5goj.png
[t26]: https://i.imgur.com/nMmA8RF.png
[t27]: https://i.imgur.com/LrXw2AS.png
[t28]: https://i.imgur.com/EyeRY6I.png
[t32]: https://i.imgur.com/KtuBPjg.png
[t33]: https://i.imgur.com/ChUzcn5.png
[t34]: https://i.imgur.com/58k6xbB.png
[t35]: https://i.imgur.com/BtyWQ3o.png
[t36]: https://i.imgur.com/z1fPKYx.png
[t37]: https://i.imgur.com/ZeL41g7.png
[t38]: https://i.imgur.com/UfKJSin.png
[t39]: https://i.imgur.com/2X4zUZl.png
[t40]: https://i.imgur.com/QwTVYzg.png
[t42]: https://i.imgur.com/UZVxGpz.png
[t50]: https://i.imgur.com/7iW6Stk.png
