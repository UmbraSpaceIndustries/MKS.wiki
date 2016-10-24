*** THIS PAGE NEEDS TO BE UPDATED FOR 0.50 ***
# Workload Efficiency and Load of UKS Modules

This is based on source code for [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.40.2.

* [Overview](#overview)
* [A primer on Factors affecting the workload efficiency of converter modules](#primer)
* [Workload Efficiency Due to Living Space and Crew Composition](#crewEfficiency)
* [Workload Efficiency Due to Workspace](#workspaceEfficiency)
    * [Workload Efficiency Example](#workloadEfficiencyEx)
* [Load Due to Machinery](#machineryLoad)
* [Load Due to Input/Output Resources](#resourceLoad)

New: [efficiency calculator online (beta)](http://bobpalmer.github.io/UmbraSpaceIndustries/efficiency.html)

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
## <a name="primer">A primer on Factors affecting the workload efficiency of converter modules

The efficiency of Converter Modules is based on multiple factors. This section summarizes them qualitatively.
For details, please have a look at the function [GetEfficiency in the sourcecode](https://github.com/BobPalmer/Kolonization/blob/master/Source/KolonyTools/KolonyTools/MKSModule.cs).

Some factors have a higher impact than others. A (!) or (!!) mark factors that have a subjectively higher impact.

* Number of Workspaces on this vessel (up to 3x Kerbal Crew) (!)
* Crew Capacity of the vessel (adds 1 Workspace per 4 Capacity)
* Kerbals stationed in this module (contribute XPRating * JobRating *Happiness) (!!)
* Kerbals stationed on this vessel (contribute XPRating * JobRating *Happiness/10)
* The Experience of each Kerbal on this vessel (level/2, or 0.1 if level 0) (!)
* The Job of each Kerbal on this vessel (Pilot 0.5 < Scientist 1.0 < Engineer 1.5) (!)
* Sum of Livingspaces of all vessels within 100m (up to 1.5x Kerbal Crew)
* Sum of CrewCapacities of all vessels within 100m (adds 1 Livingspaces per 10 Capacity)
* Sum of Kerbals in all vessels within 100m (need 5 total to not be lonely)
* Number of running modules on the vessel (each one takes an equal share of the total work available) (!!)
* Number of efficiency parts within 500m of the vessel (the more the better without a limit) (!!!)
* Percentage of Required Resources available in the module (linearly related)

Critical stuff to keep in mind

* Converters run only if crew is on the vessel or the module can be enhanced by efficiencyparts (!!)
* If the number of Kerbals within 100m is less than 5 then a strong penalty is induced for loneliness (!!)
* The Workspace : Kerbal ratio has an upper bound of 3
* The efficiency caused by Kerbal's Profession, Level, Happiness, and Loneliness is in the range of 25% to 250%
* The calculation of the efficiency happens in the following order: efficiency caused by Kerbals -> efficiency parts -> Reduction caused by Required Parts

---
## <a name="crewEfficiency">Workload Efficiency Due to Living Space and Crew Composition
Each Kerbal has an experience level from 0 to 5 (number of stars next to them) and a profession which carries a multiplier of 1.5 for engineers, 1.0 for scientists, 0.5 for pilots. Tourists provide no value. Career factor is ½ their level (using 0.5 for level 0) times the value of their profession, with a minimum value of 0.05 given to level 0 pilots.

Examples:
* Level 5 engineer would have a career factor of ½ * 5 * 1.5 = 3.75. 
* Level 3 scientist would have a career factor of ½ * 3 * 1.0 = 1.5. 
* Level 4 pilot would have a career factor of ½ * 4 * 0.5 = 1.0. 

Kerbals have a happiness factor which is the simple ratio of the amount of living space divided by number of Kerbals in the entire Kolony (livingSpace / kolonyCrew). Living space and workspace are different measurements and separate from capacity. The only modules with living space are the OKS Habitation Ring with living space for 10, and the MK-V Inflatable Habitation Module with living space for 4 _(currently not working)_. Each 10 of Crew Capacity also provides 1 Living Space.  Minimum happiness is 0.5 and maximum is 1.5.

If kerbals are at a Kolony with less than 5 total Kerbals within 100m, their happiness is reduced to 20% times the number of Kerbals present.  This directly modifies the happiness after it has been bounded - giving one Kerbal a mansion won't help!

Examples:
* Station with 8 Kerbals and a single OKS Habitation Ring would have a happiness of 10 / 8 = 1.25
* Base with 7 Kerbals and 1 MK-V Inflatable Habitation Module would have a happiness of 4 / 7 = 0.57
* Station with 4 Kerbals and a single OKS Habitation Ring would have a happiness of 10 / 4 *0.8 = 2.0 which would be limited to 1.5. You can't boost efficiency by overbuilding living space, but it did help defray the loneliness.

The effectiveness modifier for a given Kerbal is the product of their career factor and the happiness factor for the entire vessel.

Examples:
* Level 5 engineer on the first station would have an effectiveness modifier of 3.75 * 1.25 = 4.6875 
* Level 3 scientist on the base would have an effectiveness modifier of 1.5 * 0.57 = 0.855 
* Level 4 pilot on the last station would have an effectiveness modifier of 1.0 * 1.5 = 1.5 

The first efficiency variable _moduleCrewEff_ (k) expressed above is the sum of Kerbal effectiveness modifiers for the Kerbals manning that particular module.

Examples:
* Module has only the engineer staffing it, that module would have a _moduleCrewEff_ value of 4.6875 
* Module has both the scientist and pilot staffing it, that module would have a _moduleCrewEff_ value of 1.5 + 0.855 = 2.355. It is rounded to an integer only for display purposes.

The last display variable _vesselCrewEff_ (c) expressed above is the sum of Kerbal effectiveness modifiers for all Kerbals on the vessel. For example, if our three Kerbals above were on the base with happiness 0.57, all modules on the vessel would have a _vesselCrewEff_ value of (3.75 + 1.5 + 1.0) * 0.57 = 3.5625. This is 1/10 as good as directly manning the module, but is counted for every module.  This is again rounded to an integer for display purposes.


---
## <a name="workspaceEfficiency">Workload Efficiency Due to Workspace
Apart from living space, each module has workspace. The habitation modules and structural components (tubes, hubs, etc.) have 0 workspace. Mark-II modules such as the Pioneer Module, Aeroponics Module, and Kerbitat have workspace values of 1. Mark-III modules such as the Training Akademy and Mobile Refinery have workspace values of 5. Mark-V modules such as the Command Pod and the Colony Hub have workspace values of 1. The MKS Workspace Module has a workspace value of 2. The OKS Inflatable Workspace has a workspace value of 4. The Mark-V Inflatable Workshop has a workspace value of 4. The efficiency modifier _workSpace_ (s) above is the sum of workspaces on the vessel. A bonus of 25% of the vessel capacity _vesselCap_ is given.

Examples:
* Station with 2 Mark-II modules and an Inflatable Workspace and a total capacity of 6 would have (2 * 1) + 4 + (6 * 0.25) = 7.5 workspaces
* Base with 3 Mark-II modules, 2 Workspace Modules, and 1 Mark-III module and a total capacity of 16 would have (3 * 1) + (2 * 2) + (1 * 5) + (16 * 0.25) = 16 workspaces 
* Station with 6 Mark-II modules, 2 Mark-III modules, 3 Inflatable Workspace Modules, and a total capacity of 26 would have (6 * 1) + (2 * 5) + (3 * 4) + (26 * 0.25) = 34.5 workspaces 

The variable _converters_ (m) is the amount of work being done on the vessel. Most modules have one or more converters, such as the agroponics and cultivator on the Aeroponics Module, and generator on the PDU. _m_ is simply the number of active converters on the ship, regardless of whether Kerbals are in the module or not. A ship with those five converters running would have a _converters_ of 5. 

There are a number of parts that benefit from having other parts on the vessel. These efficiency parts add directly to the efficiency of the base part. For example, an OKS Agricultural Module has a _effParts_ value of 5 for the OKS Aeroponics Module, while the MK-V Inflatable Agricultural Module has a _effParts_ value of 2 for the MKS Aeroponics Module. These only get applied if the efficiency part module is inflated.

With these 5 variables we can begin to calculate the workload efficiency of a given module:
    boundedHappiness (0.5-1.5) = KolonyCrew/KolonyLivingSpace
    totalHappiness = boundedHappiness * Min(1,(KolonyCrew/5)
    
    moduleCrewEff = Level / 2 * Profession Rating * totalHappiness (only for Kerbals in the part)
    crewBonus = Level / 2 * Profession Rating * totalHappiness / 10 (for all Kerbals in the vessel)

    boundedEfficiency (0.25-2.5) = (vesselWorkSpace/vesselCrew * [moduleCrewEff +  crewBonus])/converters
	totalEfficiency = boundedEfficiency + effParts

### <a name="workloadEfficiencyEx">Workload Efficiency Example
Let's assume the following station crew:
* Level 5 engineer with an effectiveness modifier of 3.75
* Level 3 scientist with an effectiveness modifier of 1.5
* Level 4 pilot with an effectiveness modifier of 1.0

_vesselCrew_ = 3

And the following station design (OKS):
* OKS Kerbitat (2 capacity, 0 workspace, 0 living space)
* OKS Aeroponics Module (2 capacity, 2 workspace, 0 living space, 1 converters: cultivator)
* OKS Agricultural Module (4 capacity, 0 workspace, 0 living space, 1 converters: agroponics, 1* Skill scientist)
* OKS Workspace Module (2 capacity, 4 workspace, 0 living space, 0 converters)
* OKS Habitation Ring (10 capacity, 0 workspace, 10 living space, 0 converters)
* PDU (2 capacity, 0 workspace, 0 living space, 1 converter: reactor)
* Pioneer Module (2 capacity, 0 workspace, 0 living space, 0 converter)

_vesselCap_ = 2 + 2 + 4 + 2 + 10 + 2 + 2 = 24

_workSpace_ = (2 + 4) + (24 * 0.25) = 12

_livingSpace_ = 10 + (24 * 0.1) = 12.4

Happiness modifier is then 12.4 / 3 = 4.13, limited to 1.5. Having only 3/5 required Kerbals to combat loneliness drops this to 0.9.  Our crew would therefore have the following effectiveness modifiers:
* Level 5 engineer with an effectiveness modifier of 3.75 * 0.9 = 3.375
* Level 3 scientist with an effectiveness modifier of 1.5 * 0.9 = 1.35
* Level 4 pilot with an effectiveness modifier of 1.0 * 0.9 = 0.9

_vesselCrewEff_ = 3.375 + 1.35 + 0.9 = 5.625

Scenario 1: The scientist is manning the Aeroponics Module and the Inflatable Agricultural Module is **not** inflated. Only the cultivator in the Aeroponics Module is operating and no other converters are running.

_converters_ = 1
_moduleCrewEff_ = 1.35

The workload efficiency of the Aeroponics Module (and therefore of all operating converters on that module) would be:

    boundedEfficiency: (12 / 3 * [1.35 + 5.625 / 10) / 1 = 7.65, limited to 2.5 (250%)
    totalEfficiency: 2.5 + 0 = 2.5 (250%)

If we then inflate the Agricultural Module we change _effParts_ from 0 to 5:

    totalEfficiency: 2.5 + 5 = 7.5 (750%)

If we turn on the Generator in the (unmanned) PDU, we have _moduleCrewEff_ of 0 and we increase _converters_ from 1 to 2:

    boundedEfficiency: (12 / 3 * [0 + 5.625 / 10) / 2 = 1.125, or 112.5%
    totalEfficiency: 1.125 + 0 = 1.125 (112.5%)


---
## <a name="machineryLoad">Load Due to Machinery
Your _load_ is the **actual** rate at which your converters are operating. It's governed by two factors:
* The amount of `Machinery` stored in the module
* The amount of input resources available to the module, or the amount of storage for non-dumpable output resources

Many UKS modules require `Machinery` for the converters to operate. `Machinery` is slowly consumed and `Recyclables` produced. Think of this as wear-and-tear on your equipment. Most modules have storage for 2000 `Machinery` which allows them to realize the _workload efficiency_ above. If, however, the module is lacking `Machinery` and by default modules typically only have 200 `Machinery` stored, then the maximum _load_ for converters in that module would be 200 / 2000 = 10% of the _workload efficiency_ above. If your _workload efficiency_ is 250%, your _load_ with only 200 `Machinery` on board would be limited to 25%. If your _workload efficiency_ is 1250% and you have 1000/2000 `Machinery`, your _load_ would be limited to 1000 / 2000 * 1250% = 625%. Make sure you have a regular supply of `Machinery`, or have set up a production chain to make `Machinery`.

---
## <a name="resourceLoad">Load Due to Input/Output Resources
Your _load_ can fall below the above value if there aren't enough resources to consume.  It will work as fast as it can obtain resources, and the peak efficiency is modified by the ratio of ResourceAvailable/ResourceRequired for Machinery.

Example:
Need an updated example