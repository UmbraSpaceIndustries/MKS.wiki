#Efficiency of OKS/MKS Modules

_This is based on source code for [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588-1-0-2-USI-Kolonization-Systems-%28MKS-OKS%29-%280-30-2%29-2015-05-15) version 0.30.2_

OKS/MKS modules cannot operate unmanned, and their efficiency varies based on the overall structure of your station and of the kerbals that operate it. Efficiency does not change the ratio of conversions that take place on it. Three foos will still convert to two widgets, but at 100% efficiency you can convert 3:2 per tick, but at 200% efficiency you would convert 6:4 per tick. Efficiency impacts the total throughput.

There are a number of variables:
* _vesselCap_ : Total capacity of the vessel
* _workSpace_: Number of workspaces
* _livingSpace_: Number of living spaces
* _vesselCrew_: Number of kerbals on the vessel
* _converters_: Number of active converters
* _moduleCrewEff_: Overall effectiveness from the crew in the module
* _vesselCrewEff_: Aggregate effectiveness modifier for all crew on the vessel
* _effParts_: Direct modifier from efficiency parts

Each module will display an efficiency value in the following format:

    Efficiency % [crewInModule k/ workspaces s/ converters m/ vesselCrewEff c] 
    
#Efficiency From Living Space and Crew Composition
Each kerbal has an experience level from 0 to 5 (number of stars next to them) and a profession which carries a multiplier of 1.5 for engineers, 1.0 for scientists, 0.5 for pilots. Tourists provide no value. Career factor is ½ their level times the value of their profession, with a minimum value of 0.05 given to level 0 pilots. Examples:
* level 5 engineer would have an career factor of ½ * 5 * 1.5 = 3.75. 
* level 3 scientist would have a career factor of ½ * 3 * 1.0 = 1.5. 
* level 4 pilot would have a career factor of ½ * 4 * 0.5 = 1.0. 

Kerbals have a happiness factor which is the simple ratio of the amount of living space divided by number of kerbals on the entire vessel (livingSpace / shipCrew). Living space and workspace are different measurements and separate from capacity. The only modules with living space are the OKS Habitation Ring with living space for 10, and the MKS Inflatable Habitation Module with living space for 2. Minimum happiness is 0.5 and maximum is 1.5. Examples
* station with 8 kerbals and a single OKS Habitation Ring would have a happiness of 10 / 8 = 1.25
* base with 7 kerbals and 2 MKS Inflatable Habitation Modules would have a happiness of 4 / 7 = 0.57
* station with 4 kerbals and a single OKS Habitation Ring would have a happiness of 10 / 4 = 2.5 which would be limited to 1.5. You can't boost efficiency by overbuilding living space.

The effectiveness modifier for a given kerbal is the product of their career factor and the happiness factor for the entire vessel. Examples:
* level 5 engineer on the first station would have an effectiveness modifier of 3.75 * 1.25 = 4.6875 
* level 3 scientist on the base would have an effectiveness modifier of 1.5 * 0.57 = 0.855 
* level 4 pilot on the last station would have an effectiveness modifier of 1.0 * 1.5 = 1.5 

The first efficiency variable _moduleCrewEff_ (k) expressed above is the sum of kerbal effectiveness modifiers for the kerbals manning that particular module. Examples:
* module has only the engineer staffing it, that module would have a _moduleCrewEff_ value of 4.6875 
* module has both the scientist and pilot staffing it, that module would have a _moduleCrewEff_ value of 1.5 + 0.855 = 2.355. It is rounded to an integer only for display purposes.

The last display variable _vesselCrewEff_ (c) expressed above is the sum of kerbal effectiveness modifiers for all kerbals on the vessel. For example, if our three kerbals above were on the base with happiness 0.57, all modules on the vessel would have a _vesselCrewEff_ value of (3.75 + 1.5 + 1.0) * 0.57 = 3.5625. This is again rounded to an integer for display purposes.

#Efficiency From Workspace
Apart from living space, each module has workspace. The habitation modules and structural components (tubes, hubs, etc.) have 0 workspace. Mark-II modules such as the Pioneer Module, Aeroponics Module, and Kerbitat have workspace values of 1. Mark-III modules such as the Training Akademy and Mobile Refinery have workspace values of 5. The MKS Workspace Module has a workspace value of 2. The OKS Inflatable Workspace has a workspace value of 4. The efficiency modifier _workSpace_ (s) above is the sum of workspaces on the vessel. A bonus of 25% of the vessel capacity _vesselCap_ is given. Examples:
* station with two Mark-II modules and an Inflatable Workspace and a total capacity of 6 would have (2 * 1) + 4 + (6 * 0.25) = 7.5 workspaces
* base with 3 Mark-II modules, 2 Workspace Modules, and 1 Mark-III module and a total capcity of 16 would have (3 * 1) + (2 * 2) + (1 * 5) + (16 * 0.25) = 16 workspaces 
* station with 6 Mark-II modules, 2 Mark-III modules, 3 Workspace Modules, and a total capacity of 26 would have (6 * 1) + (2 * 5) + (3 * 4) + (26 * 0.25) = 34.5 workspaces 

The variable _converters_ (m) is the amount of work being done on the vessel. Most modules have one or more converters, such as the greenhouse and cultivator on the Aeroponics Module, generator on the PDU, habitat on the Kerbitat. _m_ is simply the number of active converters on the ship, regardless of whether kerbals are in the module or not. A ship with those four converters running would have an _converters_ of 4. 

There are a number of modules that benefit from having other modules on the vessel. These efficiency parts add directly to the efficiency of the base module. For example, OKS Agricultural Module has a _effParts_ value of 5 for the OKS Aeroponics Module, while MKS Inflatable Agricultural Module has a _effParts_ value of 2 for the MKS Aeroponics Module. The OKS Habitation Ring adds 5 to the efficiency an OKS Kerbitat while the MKS Inflatable Habitation Module adds 2 to the efficiency of an MKS Kerbitat. These only get applied if the efficiency part module is inflated.

With these 5 variables we can begin to calculate the efficiency of a given module:

    boundedEfficiency = 0.25 <= (workSpace/vesselCrew*moduleCrewEff + workSpace/vesselCrew/10)/converters <= 2.5
    totalEfficiency = boundedEfficiency + effParts

### Example
Let's assume the following station crew:
* level 5 engineer with an effectiveness modifier of 3.75
* level 3 scientist with an effectiveness modifier of 1.5
* level 4 pilot with an effectiveness modifier of 1.0
_vesselCrew_ = 3

And the following station design (OKS):
* Kerbitat (2 capacity, 1 workspace, 0 living space, 1 converter: habitat)
* Aeroponics Module (2 capacity, 1 workspace, 0 living space, 2 converters: greenhouse, cultivator)
* Agricultural Module (0 capacity, 0 workspace, 0 living space, 0 converters)
* Workspace Module (0 capacity, 4 workspace, 0 living space, 0 converters)
* Habitation Ring (10 capacity, 0 workspace, 10 living space, 0 converters)
* PDU (2 capacity, 1 workspace, 0 living space, 1 converter: pdu)
* Pioneer Module (2 capacity, 1 workspace, 0 living space, 1 converter: greenhouse)
_vesselCap_ = 2 + 2 + 10 + 2 + 2 = 18
_workSpace_ = (1 + 1 + 4 + 1) + (18 * 0.25) = 11.5
_livingSpace_ = 10

Happiness modifier is then 10 / 3 = 3.33, limited to 1.5. Our crew would therefore have the following effectiveness modifiers:
* level 5 engineer with an effectiveness modifier of 3.75 * 1.5 = 5.625
* level 3 scientist with an effectiveness modifier of 1.5 * 1.5 = 2.25
* level 4 pilot with an effectiveness modifier of 1.0 * 1.5 = 1.5
_vesselCrewEff_ = 5.625 + 2.25 + 1.5 = 9.375

Scenario 1: The scientist is manning the Aeroponics Module and the Inflatable Agricultural Module is __not__ inflated. Only the cultivator in the Aeroponics Module is operating and no other converters are running. 
_converters_ = 1
_moduleCrewEff_ = 2.25

The efficiency of the Aeroponics Module (and therefore of all operating converters on that module) would be:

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

As would the efficiency of all of the other modules change as each converter is activated. Adding a 4th kerbal:
* level 1 engineer with an effectiveness modifier of (1/2 * 1 * 1.5) * 1.5 = 1.125

If stationed in the PDU, _moduleCrewEff_ of 1.125, and _vesselCrew_ increases from 3 to 4 but _converters_ remains unchanged because it was running previously:

    boundedEfficiency: (11.5 / 4 * 1.125 + 11.5 / 4 / 10) / 4 = 0.88 (88%)
    totalEfficiency: 0.88 + 0 = 0.88 (88%)

And the Aeroponics Module would change again because of the increase to _vesselCrew_:

    boundedEfficiency: (11.5 / 4 * 2.25 + 11.5 / 4 / 10) / 4 = 1.69 (169%)
    totalEfficiency: 1.69 + 5 = 6.69 (669%)