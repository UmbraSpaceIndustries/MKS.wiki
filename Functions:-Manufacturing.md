_Additional information can be found in the [KSPedia](https://github.com/dboi88/USI-MKS-KSPedia) Parts & Supplies Manufacturing and Resource Processing pages_

One of the key strategies of the mod is determining whether your base will be resupplied externally or provide for its own needs by manufacturing resources.

There are different parts that can convert one or more resources into other resources.  All of them require  :zap:`ElectricCharge` and :gear:`Machinery`.  The larger parts are more efficient at the conversions, but require more :zap:`ElectricCharge` and :gear:`Machinery`.  Some of the conversion chains require resources that are [[minable | Functions: Mining]] while others must be manufactured.  Most parts have converters that only  produce a single resource, but two, the Tundra Recycling Plant and Tundra Assembly Plant, can produce more than one resource at a time.

:zap:`ElectricCharge` is a special case in that it is stock resource.  MKS provides parts dedicated specifically to managing the resource chain for its [[reactors | Parts: Reactors]].

The sections below show the parts that can produce each resource.  The tables list for each converter the required :zap:`ElectricCharge`, :gear:`Machinery', input resources, and output resource required per hour, along with their efficiency, calculated as the amount of output resource divided by the sum of the input resources.

> For example, Ranger Portable Smelter converts 6.48 `Substrate` into 0.26 `Chemicals` per hour

> 0.26 / 6.48 = 4%

> As another example, the Tundra Assembly plant uses 17.82 `Organics`, 5.94 `SpecializedParts`, and 5.94 `MaterialKits`  to produce 29.7 `ColonySupplies`

> 17.82 + 5.94 + 5.94 = 29.7 resources input

> 29.7 output / 29.7 input = 100%

The resources that can be manufactured are:
* [Chemicals](#chemicals)
* [ColonySupplies](#colonysupplies)
* [ElectricCharge](#electriccharge)
* [Fertilizer](#fertilizer)
* [Machinery](#machinery)
* [Metal](#metal)
* [MaterialKits](#materialkits)
* [Organics](#organics)
* [Polymers](#polymers)
* [RefinedExotics](#refinedexotics)
* [Silicon](#silicon)
* [SpecializedParts](#specializedparts)
* [Supplies](#supplies)
* [Water](#water)

---

##Chemicals

| Part                                    | Module    | :zap:   | :gear:  | Input            | Output           | Ratio  | 
|:----------------------------------------|:----------|:-------:|:-------:|:----------------:|:----------------:|:------:|
| 'Ranger' Smelt-O-Matic Portable Smelter | Chemicals | 6,732   | 0.00167 | 6.48 `Minerals`  | 0.2592 `Chemicals` | 4% | 
| 'Tundra' Industrial Refinery            | Chemicals | 114,192 | 0.14333 | 109.8 `Minerals`   | 4.392 `Chemicals` | 4% |
| 'Tundra' Recycling Module               | Recycling | 221,760 | 0.14333 | 138.6 `Recyclables`| 27.72 `Chemicals`| 20%<sup>[1](#footnote-1)</sup> |

---

##ColonySupplies
| Part                    | Module         | :zap: | :gear:  | Input            | Output           | Ratio  | 
|:------------------------|:---------------|:-----:|:-------:|:----------------:|:----------------:|:------:|
| 'Tundra' Assembly Plant | ColonySupplies | 59,400| 0.14333 | 17.82 `Organics` + 5.94 `SpecializedParts` + 5.94 `MaterialKits` | 29.7 `ColonySupplies` | 100% |

---

##ElectricCharge
| Part                        | Module     | :zap:   | :gear:  | Input              | Output                 | Ratio  | 
|:----------------------------|:-----------|:-------:|:-------:|:------------------:|:----------------------:|:------:|
| 'Tundra' Nuclear Fuel Plant | Breeder    | 161,280 | 0.1433  | 144 `DepletedFuel` | 29.7 `EnrichedUranium` | 20.6%  |
| 'Tundra' Nuclear Fuel Plant | Centrifuge | 161,280 | 0.1433  | 144 `Uraninite`    | 29.7 `EnrichedUranium` | 20.6%  |
---

## Fertilizer

Intended for initial, small bases as the output is low.  Units are shown per hour.

| Part                                    | Module    | :zap: | :gear:  | Input            | Output           | Ratio  | 
|:----------------------------------------|:----------|:-----:|:-------:|:----------------:|:----------------:|:------:|
| 'Ranger' Crush-O-Matic Portable Extractor | Fertilizer(G) | 6,336 | 0.00167 | 5.76 `Gypsum`   | 0.58 `Fertilizer` | 10.1% |  
| 'Ranger' Crush-O-Matic Portable Extractor | Fertilizer(M) | 6,732 | 0.00167 | 6.48 `Minerals` | 0.26 `Fertilizer` | 4.0% |  
|'Tundra' Agriculture Support Module | Fertilizer(G) | 107,712 | 0.1433 | 108 `Gypsum`   | 9.79 `Fertilizer` | 9.1% |
|'Tundra' Agriculture Support Module | Fertilizer(G) | 114,192 | 0.1433 | 108 `Minerals` | 4.39 `Fertilizer` | 4.1% |

---

##Machinery

| Part                        | Module    | :zap: | :gear:  | Input            | Output           | Ratio  | 
|:----------------------------|:----------|:-----:|:-------:|:----------------:|:----------------:|:------:|
| MKS 'Tundra' Assembly Plant | Machinery | 59,400| 0.14333 | 5.94 `SpecializedParts` + 23.76 `MaterialKits` | 29.7 `Machinery` | 100% |
| MKS 'Ranger' Workshop       | Machinery | 201,600| 0.18   | 20.16 `SpecializedParts` + 80.64 `MaterialKits` | 100.8 `Machinery` | 100% |

---

##MaterialKits

| Part                     | Module     | :zap:  | :gear:  | Input             | Output           | Ratio  | 
|:-------------------------|:-----------|:------:|:-------:|:-----------------:|:----------------:|:------:|
| 'Tundra' Assembly Plant  |MaterialKits| 59,400 | 0.14333 | 11.88 `Metal` + 11.88 `Polymers` + 5.94 `Chemicals` | 29.7 `MaterialKits` | 100% |
| 'Ranger' Workshop        |MaterialKits| 201,600 | 0.18   | 40.32 `Metal` + 40.32 `Polymers` + 20.16 `Chemicals` | 100.8 `MaterialKits` | 100% |

---

##Metal

| Part                                    | Module     | :zap:  | :gear:  | Input             | Output           | Ratio  | 
|:----------------------------------------|:-----------|:------:|:-------:|:-----------------:|:----------------:|:------:|
| 'Ranger' Smelt-O-Matic Portable Smelter | 'Metals'   |   6,732| 0.00167 | 6.48 `MetallicOre`| 0.2592 `Metal` | 4% |
| 'Tundra' Industrial Refinery            | 'Metals'   | 114,192| 0.14333 | 109.8 `MetallicOre`| 4.392 `Metal` | 4% |
| 'Tundra' Recycling Module               | 'Recycling'| 221,760| 0.14333 | 138.6 `Recyclables` | 27.72 `Metal`| 20%<sup>[1](#footnote-1)</sup> |

---

##Organics

| Part                        | Module         | :zap:  | :gear:  | Input       | Output              | Ratio  | 
|:----------------------------|:---------------|:------:|:-------:|:-----------:|:-------------------:|:------:|
|'Duna' Agricultural          | Agriculture(D) | 19,656 | 0.00667 |  9.0 `Dirt` + 9.0 `Water` + 0.72 `Organics` + 0.01833 `Fertilizer` | 0.90 `Organics` | 4.8% |
|'Duna' Agricultural          | Agriculture(S) | 18,504 | 0.00667 |  8.1 `Substrate` + 8.1 `Water` 0.65 `Organics` + 0.03167 `Fertilizer` | 1.62 `Organics` | 9.6% |
|'Tundra' Agriculture (2.5m)  | Agriculture(D) | 32,616 | 0.00667 | 14.94 `Dirt` + 14.94 `Water` 1.2 `Organics` + 0.03 `Fertilizer` | 1.94 `Organics` | 6.2% |
|'Tundra' Agriculture (2.5m)  | Agriculture(S) | 30,852 | 0.00667 | 13.5 `Substrate` + 13.5 `Water` + 1.08 `Organics` + 0.0533 `Fertilizer` | 2.7 `Organics`| 9.6% |
|'Tundra' Agriculture (3.75m) | Agriculture(D) | 56,556 | 0.02833 | 25.92 `Dirt` + 25.92 `Water` + 2.07 `Organics` + 0.05167 `Fertilizer` | 2.59 `Organics` | 4.8% | 
|'Tundra' Agriculture (3.75m) | Agriculture(S) | 53,856 | 0.02833 | 23.58 `Substrate` + 23.58 `Water` + 1.89 `Organics` + 0.095 `Fertilizer`  | 4.72 `Organics` | 9.6% |

---

##Polymers
| Part                                    | Module   | :zap:  | :gear:  | Input            | Output          | Ratio  | 
|:----------------------------------------|:---------|:------:|:-------:|:----------------:|:---------------:|:------:|
| 'Ranger' Smelt-O-Matic Portable Smelter | Polymer  |  6,732 | 0.00167 | 6.48 `Substrate` | 0.2592 `Polymers` | 4%   |
| 'Tundra' Industrial Refinery            | Polymers |114,192 | 0.1433  | 109.8 `Substrate`  | 4.392 `Polymers` | 4%   |
| 'Tundra' Recycling Module               | Recycling|221,760 | 0.1433  |138.6 `Recyclables` | 27.72 `Polymers`| 20%<sup>[1](#footnote-1)</sup>  |

---

##RefinedExotics

| Part                         | Module   | :zap:   | :gear:  | Input            | Output          | Ratio  | 
|:-----------------------------|:---------|:-------:|:-------:|:----------------:|:---------------:|:------:|
| 'Tundra' Industrial Refinery |  RefinedExotics | 98,928 | 0.1433  | 16.488 `ExoticMinerals` + 16.488 `RareMetals` + 49.464 `Chemicals` | 16.488 `RefinedExotics`  | 20% |

---

##Silicon

| Part                         | Module   | :zap:   | :gear:  | Input            | Output          | Ratio  | 
|:-----------------------------|:---------|:-------:|:-------:|:----------------:|:---------------:|:------:|
| 'Tundra' Industrial Refinery |  Silicon | 114,192 | 0.1433  | 109.8 `Silicate` | 4.392 `Silicon`  | 4% |

---

##SpecializedParts

| Part                   | Module   | :zap:   | :gear:  | Input            | Output          | Ratio  | 
|:-----------------------|:---------|:-------:|:-------:|:----------------:|:---------------:|:------:|
|'Tundra' Assembly Plant | SpecializedParts | 81,792 | 0.1433 | 5.112 `RefinedExotics` + 51.12 `Silicon` | 25.56 `SpecializedParts` | 45.45% |

---
##Supplies

See [Agriponics](https://github.com/BobPalmer/USI-LS/wiki/Parts:-Converters#agroponics) and [Cultivate](https://github.com/BobPalmer/USI-LS/wiki/Parts:-Converters#cultivate) in USI-LS

---

##Water
| Part                                | Module     | :zap:   | :gear:  | Input            | Output          | Ratio  | 
|:------------------------------------|:-----------|:-------:|:-------:|:----------------:|:---------------:|:------:|
| 'Tundra' Agriculture Support Module | Water(Hyd) | 107,712 | 0.1433  | 97.92 `Hydrates`   | 9.792 `Water` | 10% |
| 'Tundra' Agriculture Support Module | Water(Kar) | 114,192 | 0.1433  | 109.8 `Karbonite`  | 4.392 `Water`    | 4% |
| 'Tundra' Agriculture Support Module | Water(Ore) | 114,192 | 0.1433  | 109.8 `Ore`        | 4.392 `Water`    | 4% |

===

###Footnotes
<a name="footnote-1"><sup>1</sup> The output efficiency is actually 57.7% as the Recycling Module  produces [Chemicals](#chemicals), [Metals](#metals), and [Polymers](#polymers) at the same time
