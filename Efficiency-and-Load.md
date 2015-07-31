# Workload Efficiency and Load of UKS Modules

_This is based on source code for [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_

* [Overview](#overview)
* [Workload Efficiency Due to Living Space and Crew Composition](#crewEfficiency)
* [Workload Efficiency Due to Workspace](#workspaceEfficiency)
    * [Workload Efficiency Example](#workloadEfficiencyEx)
* [Load Due to Machinery](#machineryLoad)
* [Load Due to Input/Output Resources](#resourceLoad)

## <a name="overview">Overview
There are two types of _efficiency_ in a UKS system. One is _economic efficiency_. Economic efficiency is the ratio of how one resource gets converted into another resource. The stock ISRU part will convert `Ore` into `MonoPropellant` among other things. It will consume 0.5 `Ore` and 30 `ElectricCharge`, and produce 1.0 `MonoPropellant` and do that every second. The _economic efficiency_ of this conversion could be stated as `1 Ore: 2 MonoPropellant`, and we'll ignore `ElectricCharge` here because we'll assume we're working in an environment where solar panels provide us with limitless `ElectricCharge`. The _economic efficiency_ doesn't tell us how quickly we can convert `Ore` to `MonoPropellant`, just that we'll need one unit of the former to produce two units of the latter.

There is also a _workload efficiency_ which is what governs the throughput of the conversion. The ISRU part could produce as much as 1.0 `MonoPropellant` per second from 0.5 `Ore` per second, but it can't produce more. That would be the 100% _workload efficient_ state of the IRSU. It could produce less, though. If your drill is only extracting 0.25 `Ore` per second, you could only produce 0.5 `MonoPropellant` per second. You have a 50% _workload efficiency_. If you need more than 1.0 `MonoPropellant` per second, you'll need a 2nd ISRU. Stock component conversions can range from 0% to 100% _workload efficiency_ and are only limited by constraining the supply of input resources (the `Ore` or the `ElectricCharge` in this case) or by having no place to store the output resources in the case of a conversion that doesn't dump excess.

UKS _economic efficiency_ works exactly as stock all the time. However, it has a more complex system for _workload efficiency_. UKS converters cannot operate unmanned, and their _workload efficiency_ varies based on the overall structure of your station and of the Kerbals that operate it. You can have _workload efficiencies_ below 100%, even when you have an abundance of input resources and plenty of space to store your output, and you can have _workload efficiencies_ above 100% by having a well-designed vessel and a well selected crew. 

There are a number of variables:
* _vesselCap_: Total capacity of the vessel
* _workSpace_: Number of workspaces
* _livingSpace_: Number of living spaces
* _vesselCrew_: Number of Kerbals on the vessel
* _converters_: Number of active converters
* _moduleCrewEff_: Overall effectiveness from the crew in the module
* _vesselCrewEff_: Aggregate effectiveness modifier for all crew on the vessel
* _effParts_: Direct modifier from efficiency parts
* _crewBonus_: Workload bonus from additional crew and workspace on the vessel

Each module will display a workload efficiency value in the following format:

    Efficiency % [crewInModule k/ workspaces s/ converters m/ vesselCrewEff c] 

---
## <a name="crewEfficiency">Workload Efficiency Due to Living Space and Crew Composition
Each Kerbal has an experience level from 0 to 5 (number of stars next to them) and a profession which carries a multiplier of 1.5 for engineers, 1.0 for scientists, 0.5 for pilots. Tourists provide no value. Career factor is ½ their level times the value of their profession, with a minimum value of 0.05 given to level 0 pilots.

Examples:
* Level 5 engineer would have a career factor of ½ * 5 * 1.5 = 3.75. 
* Level 3 scientist would have a career factor of ½ * 3 * 1.0 = 1.5. 
* Level 4 pilot would have a career factor of ½ * 4 * 0.5 = 1.0. 

Kerbals have a happiness factor which is the simple ratio of the amount of living space divided by number of Kerbals on the entire vessel (livingSpace / shipCrew). Living space and workspace are different measurements and separate from capacity. The only modules with living space are the OKS Habitation Ring with living space for 10, and the MK-V Inflatable Habitation Module with living space for 4. Minimum happiness is 0.5 and maximum is 1.5.

Examples:
* Station with 8 Kerbals and a single OKS Habitation Ring would have a happiness of 10 / 8 = 1.25
* Base with 7 Kerbals and 1 MK-V Inflatable Habitation Module would have a happiness of 4 / 7 = 0.57
* Station with 4 Kerbals and a single OKS Habitation Ring would have a happiness of 10 / 4 = 2.5 which would be limited to 1.5. You can't boost efficiency by overbuilding living space.

The effectiveness modifier for a given Kerbal is the product of their career factor and the happiness factor for the entire vessel.

Examples:
* Level 5 engineer on the first station would have an effectiveness modifier of 3.75 * 1.25 = 4.6875 
* Level 3 scientist on the base would have an effectiveness modifier of 1.5 * 0.57 = 0.855 
* Level 4 pilot on the last station would have an effectiveness modifier of 1.0 * 1.5 = 1.5 

The first efficiency variable _moduleCrewEff_ (k) expressed above is the sum of Kerbal effectiveness modifiers for the Kerbals manning that particular module.

Examples:
* Module has only the engineer staffing it, that module would have a _moduleCrewEff_ value of 4.6875 
* Module has both the scientist and pilot staffing it, that module would have a _moduleCrewEff_ value of 1.5 + 0.855 = 2.355. It is rounded to an integer only for display purposes.

The last display variable _vesselCrewEff_ (c) expressed above is the sum of Kerbal effectiveness modifiers for all Kerbals on the vessel. For example, if our three Kerbals above were on the base with happiness 0.57, all modules on the vessel would have a _vesselCrewEff_ value of (3.75 + 1.5 + 1.0) * 0.57 = 3.5625. This is again rounded to an integer for display purposes.

---
## <a name="workspaceEfficiency">Workload Efficiency Due to Workspace
Apart from living space, each module has workspace. The habitation modules and structural components (tubes, hubs, etc.) have 0 workspace. Mark-II modules such as the Pioneer Module, Aeroponics Module, and Kerbitat have workspace values of 1. Mark-III modules such as the Training Akademy and Mobile Refinery have workspace values of 5. Mark-V modules such as the Command Pod and the Colony Hub have workspace values of 1. The MKS Workspace Module has a workspace value of 2. The OKS Inflatable Workspace has a workspace value of 4. The Mark-V Inflatable Workshop has a workspace value of 4. The efficiency modifier _workSpace_ (s) above is the sum of workspaces on the vessel. A bonus of 25% of the vessel capacity _vesselCap_ is given.

Examples:
* Station with 2 Mark-II modules and an Inflatable Workspace and a total capacity of 6 would have (2 * 1) + 4 + (6 * 0.25) = 7.5 workspaces
* Base with 3 Mark-II modules, 2 Workspace Modules, and 1 Mark-III module and a total capacity of 16 would have (3 * 1) + (2 * 2) + (1 * 5) + (16 * 0.25) = 16 workspaces 
* Station with 6 Mark-II modules, 2 Mark-III modules, 3 Inflatable Workspace Modules, and a total capacity of 26 would have (6 * 1) + (2 * 5) + (3 * 4) + (26 * 0.25) = 34.5 workspaces 

The variable _converters_ (m) is the amount of work being done on the vessel. Most modules have one or more converters, such as the greenhouse, agroponics and cultivator on the Aeroponics Module, generator on the PDU, and habitat on the Kerbitat. _m_ is simply the number of active converters on the ship, regardless of whether Kerbals are in the module or not. A ship with those five converters running would have a _converters_ of 5. 

There are a number of modules that benefit from having other modules on the vessel. These efficiency parts add directly to the efficiency of the base module. For example, an OKS Agricultural Module has a _effParts_ value of 5 for the OKS Aeroponics Module, while the MK-V Inflatable Agricultural Module has a _effParts_ value of 2 for the MKS Aeroponics Module. The OKS Habitation Ring adds 5 to the efficiency of an OKS Kerbitat, while the MK-V Inflatable Habitation Module adds 2 to the efficiency of an MKS Kerbitat. These only get applied if the efficiency part module is inflated.

Here is an overview of the boni for all efficiency parts

Module           | [MK3 Fabrication Module](https://github.com/BobPalmer/MKS/wiki/MK-III-%E2%80%93-Refining-and-Manufacturing#fabrication-module) | [MK3 Fuel Refinery](https://github.com/BobPalmer/MKS/wiki/MK-III-%E2%80%93-Refining-and-Manufacturing#fuel) | [MK3 Refinery](https://github.com/BobPalmer/MKS/wiki/MK-III-%E2%80%93-Refining-and-Manufacturing#refinery) | [MKS Aeroponics](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#aeroponics) | [MKS Kerbitat](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#kerbitat-module) | [OKS Aeroponics](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#aeroponics-module) | [OKS Kerbitat](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#kerbitat-module)
-----------------|----------------|-------------------|--------------|----------------|--------------|----------------|--------------
Efficiency Part  |                |                   |              |                |              |                |
[MKV Workshop](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#mk-v-inflatable-workshop)     |              1 |                   |              |                |              |                |
[MKV CommLab](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#mk-v-comm-lab)      |                |                 1 |              |                |              |                |
[MKV Smelter](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_Smelter)      |                |                   |            1 |                |              |                |
[MKV Sifter](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_Sifter)       |                |                   |            1 |                |              |                |
[MKV AgModule](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_AgModule)     |                |                   |              |              2 |              |                |
[MKV HabModule](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_HabModule)    |                |                   |              |                |            2 |                |
[OKS AgModule](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#oks-agricultural-module)    |                |                   |              |                |              |              5 |
[OKS HabRing](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#oks-habitation-ring)      |                |                   |              |                |              |                | 5
[OKS Workspace](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#oks-workspace-module)    |   1            |                   |            1 |                |              |                |
[USILS Nom-O-Matic 25000](https://github.com/BobPalmer/USI-LS) |                |                   |              |              4 |              | 4              |
   

A _crewBonus_ is applied for additional crew on the ship. For MK-II and MK-III parts this is 10% (0.10) of the workSpace/vesselCrew ratio for the entire vessel. For MK-V parts it is 50% (0.50) for the entire vessel, on the assumption that MK-V vessels are much smaller. 

With these 5 variables we can begin to calculate the workload efficiency of a given module:

    boundedEfficiency = 0.25 <= (workSpace/vesselCrew * moduleCrewEff + workSpace/vesselCrew * crewBonus)/converters <= 2.5
	totalEfficiency = boundedEfficiency + effParts

### <a name="workloadEfficiencyEx">Workload Efficiency Example
Let's assume the following station crew:
* Level 5 engineer with an effectiveness modifier of 3.75
* Level 3 scientist with an effectiveness modifier of 1.5
* Level 4 pilot with an effectiveness modifier of 1.0

_vesselCrew_ = 3

And the following station design (OKS):
* Kerbitat (2 capacity, 1 workspace, 0 living space, 1 converter: habitat)
* Aeroponics Module (2 capacity, 1 workspace, 0 living space, 3 converters: greenhouse, agroponics, and cultivator)
* Agricultural Module (0 capacity, 0 workspace, 0 living space, 0 converters)
* Workspace Module (0 capacity, 4 workspace, 0 living space, 0 converters)
* Habitation Ring (10 capacity, 0 workspace, 10 living space, 0 converters)
* PDU (2 capacity, 1 workspace, 0 living space, 1 converter: pdu)
* Pioneer Module (2 capacity, 1 workspace, 0 living space, 1 converter: greenhouse)

_vesselCap_ = 2 + 2 + 10 + 2 + 2 = 18

_workSpace_ = (1 + 1 + 4 + 1) + (18 * 0.25) = 11.5

_livingSpace_ = 10

Happiness modifier is then 10 / 3 = 3.33, limited to 1.5. Our crew would therefore have the following effectiveness modifiers:
* Level 5 engineer with an effectiveness modifier of 3.75 * 1.5 = 5.625
* Level 3 scientist with an effectiveness modifier of 1.5 * 1.5 = 2.25
* Level 4 pilot with an effectiveness modifier of 1.0 * 1.5 = 1.5

_vesselCrewEff_ = 5.625 + 2.25 + 1.5 = 9.375

Scenario 1: The scientist is manning the Aeroponics Module and the Inflatable Agricultural Module is **not** inflated. Only the cultivator in the Aeroponics Module is operating and no other converters are running.

_converters_ = 1
_moduleCrewEff_ = 2.25

The workload efficiency of the Aeroponics Module (and therefore of all operating converters on that module) would be:

    boundedEfficiency: (11.5 / 3 * 2.25 + 11.5 / 3 / 10) / 1 = 9.01, limited to 2.5 (250%)
    totalEfficiency: 2.5 + 0 = 2.5 (250%)

If we then inflate the Agricultural Module we change _effParts_ from 0 to 5:

    totalEfficiency: 2.5 + 5 = 7.5 (750%)

If we turn on the PDU in an unmanned module, we have _moduleCrewEff_ of 0 and we increase _converters_ from 1 to 2:

    boundedEfficiency: (11.5 / 3 * 0 + 11.5 / 3 / 10) / 2 = 0.191, limited to 0.25 (25%)
    totalEfficiency: 0.25 + 0 = 0.25 (25%)

If we also turn on the greenhouse converter in the Pioneer manned by the pilot, we have _moduleCrewEff_ of 1 and increase _converters_ from 2 to 3:

    boundedEfficiency: (11.5 / 3 * 1 + 11.5 / 3 / 10) / 3 = 1.41 (141%)
    totalEfficiency: 1.41 + 0 = 1.41 (141%)

If we then also turn on the greenhouse in the Aeroponics Module, we then change _converters_ from 3 to 4:

    boundedEfficiency: (11.5 / 3 * 2.25 + 11.5 / 3 / 10) / 4 = 2.25 (225%)
    totalEfficiency: 2.25 + 5 = 7.25 (725%)

As would the efficiency of all of the other modules change as each converter is activated. Adding a 4th Kerbal:
* Level 1 engineer with an effectiveness modifier of (1/2 * 1 * 1.5) * 1.5 = 1.125

If stationed in the PDU, _moduleCrewEff_ of 1.125, and _vesselCrew_ increases from 3 to 4 but _converters_ remains unchanged because it was running previously:

    boundedEfficiency: (11.5 / 4 * 1.125 + 11.5 / 4 / 10) / 4 = 0.88 (88%)
    totalEfficiency: 0.88 + 0 = 0.88 (88%)

And the Aeroponics Module would change again because of the increase to _vesselCrew_:

    boundedEfficiency: (11.5 / 4 * 2.25 + 11.5 / 4 / 10) / 4 = 1.69 (169%)
    totalEfficiency: 1.69 + 5 = 6.69 (669%)

---
## <a name="machineryLoad">Load Due to Machinery
Your _load_ is the **actual** rate at which your converters are operating. It's governed by two factors:
* The amount of `Machinery` stored in the module
* The amount of input resources available to the module, or the amount of storage for non-dumpable output resources

Many UKS modules require `Machinery` for the converters to operate. `Machinery` is slowly consumed and `Recyclables` produced. Think of this as wear-and-tear on your equipment. Most modules have storage for 2000 `Machinery` which allows them to realize the _workload efficiency_ above. If, however, the module is lacking `Machinery` and by default modules typically only have 200 `Machinery` stored, then the maximum _load_ for converters in that module would be 200 / 2000 = 10% of the _workload efficiency_ above. If your _workload efficiency_ is 250%, your _load_ with only 200 `Machinery` on board would be limited to 25%. If your _workload efficiency_ is 1250% and you have 1000/2000 `Machinery`, your _load_ would be limited to 1000 / 2000 * 1250% = 625%. Make sure you have a regular supply of `Machinery`, or have set up a production chain to make `Machinery`.

---
## <a name="resourceLoad">Load Due to Input/Output Resources
Your _load_ can fall below the above value if there aren't enough resources to consume.

Example:
We have a small base with a Pioneer Module with a _workload efficiency_ of 250%. The greenhouse converter can consume 0.0002 `Mulch`/s and produce 0.0001 `Supplies`/s when at a _workload efficiency_ of 100%. With our improved _workload efficiency_ of 250%, it can theoretically consume 0.0005 `Mulch`/s and produce 0.00025 `Supplies`/s. If we have 1000 `Machinery`/2000, our _load_ can go no higher than 1000 / 2000 * 250% = 125% until we bring in more `Machinery`. So we are now limited to consuming 0.00025 `Mulch`/s and producing 0.000125 `Supplies`/s. 

The station has 3 Kerbals on board each producing 0.00005 `Mulch`/s or 0.00015 `Mulch`/s combined. If there is `Mulch` in storage, the greenhouse converter will run with a load of 125% consuming 0.00025 `Mulch`/s. If the storage runs out, the converter will only have 0.00015 `Mulch`/s to consume, which is 0.00015 / 0.0002 = 75% efficiency. Though the converter could run as high as 250% workload efficiency, it's limited to 125% due to the lack of `Machinery`, and then to 75% due to the lack of input resources.