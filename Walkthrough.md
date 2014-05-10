### **So you want to build a colony?**

This tutorial will walk through the steps for incrementally building a colony.  When complete, our colony will be completely self sufficent and support up to ten Kerbals.


### **Mission 1:  Planetary Survey**

The first thing you will need to do is survey the planet or moon you plan on colonizing.  If the system you're colonizing has multiple orbiting bodies, consider doing a system wide survey.  What we're doing is looking for all of the natural resources we'll need for our colony (Minerals, Ore, Substrate, Kethane, and Water) and selecting the best potential site for our colony.

**Post-Mission:  Colony Site Selection**

Once your system scan is complete, you're going to want to figure out the best location for your colony.  Other than the obvious requirement of relatively level ground, you will need to figure out how you will bring all of the needed resources to your colony site.  These resources can be broken down into two main categories:

**Agriculture**
Substrate and Water (and optionally, Kethane since it can be used in a water generator) are used to make the EnrichedSoil you will need for agriculture.  This is a non-consumed resource, so it's not as critical that this be at your main colony site (i.e. you can always ship this in if need be).

**Manufacturing**
Minerals and Ore are used for all of the manufacturing and construction processes.  You'll use a lot of this stuff on an ongoing basis (at least until you can complete a closed loop colony), so it's generally considered critical that your first Colony start on a node that has both of these resources.  Most planets and moons should have at least one or two potential sites that have access to both.

**Selecting your site:**

**Best**:  Find a spot with overlapping Minerals, Ore, Kethane, Substrate, and Water.  This will be extraordinarilly rare, but would always be the first choice.

**Multi-Site options**:  If you can't find an all-in-one site, consider ones that have complimentary resources (Substrate/Water, Substrate/Kethane, or Minerals/Ore).  Your first pick should almost always be a Minerals/Ore site.  If you cannot find an adequate one and the planetary body has low gravity, you can always transport resources.  You can also pull resources from an orbiting moon and drop resources in (i.e. Duna).  The inline resource containers are designed for this option as they have very high crash tolerances and can be dropped to your site if need be.

**Worst case**:  If you cannot find overlapping resources, you will have to plan for multiple resource harvesting operations.  To keep resource constraints light, plan on harvesting resources in their raw form with conventional craft, then handle refining in a central location.

_**For our scenario, we will place our colony on the Mun, centered on a Metal/Ore/Substrate hybrid deposit.  We will have to ship in our water for agriculture from a secondary site, or convert it from Kethane or LFO.**_

### **Mission 2:  Site Survey**

At this point, you should have at least one prime colony site scoped out that includes (at a minimum) Ore, Minerals, and Substrate.  Kethane and Water are bonuses!  The next step will be to send an unmanned rover to the site, and make sure we find a nice, large, level area for our Colony.  If you determine that it is unsuitable, you will need to review additional sites.  Stick to Missions 1 and 2 until you have at least one prime and level spot selected and scouted.

### **Mission 3:  Pioneer Colony Construction** ###

**Mission Preplanning:  Colony Planning**

Before we begin construction, we'll want plan out all of the structures we will need to support our Colony.  To faciltiate this, an MKS worksheet is included in the GitHub repo.  Our end-game is to have all of the stuff we need to be 100% self sufficient and support our colony of 10 Kerbals.  To keep things simple, we'll build up our Colony in phases.  As you become more comfortable with MKS, you may change your mission planning to aim for optimum efficiency, faster build times, etc.

For our first colonization mission, we'll focus on our initial site and add in all of the modules needed to build ConstructionParts.  These parts are required for almost all of our MKS modules, and can be built with a ConstructionHub.  The ConstructionHub is one of the few modules (others include the ColonyHub, and (to a limited extent) the PDU) that do not require ConstructionParts to operate.

**Mission MKS Payload (May require multiple launches):**
* 1 ColonyHub
* 1 ConstructionHub
* 1 Mining Storage Hut (NOT inline - the jumbo one with the red cap!)
* 1 Supply Storage Hut (NOT inline - the jumbo one with the red cap!)
* 1 Power Distribution Unit (PDU)

**Other Equipment:**
* Pioneer Crew (Two Kerbals)
* Drilling unit (All Kethane drills have been modified to also mine Ore/Substrate/Water/Kethane)
* Life Support (Enough to support our crew for 500 days)
* ColonySupplies (A 500 day supply, or 100 units with this MKS payload)
* Connectivity (KAS, Docking Ports, etc.) to ensure all four MKS modules above are connected.
* Power (The PDU should be able to support our initial colony, but having supplemental solar power can help, especially in mining operations)

**PunchCards, Colony Supplies, and Colony Control**
Unlike expendable spacecraft with short lifespans, MKS modules represent fixed structures and as such, operate with slightly different rules.  

* MKS modules require Colony Supplies to function.  These supplies are bundles of robotics, computers, and spare parts and abstract the wear and tear and repairs needed on a semi-permanent structure.
* MKS modules also require PunchCards to operate.  These represent compute power, commands, etc. used to enable and coordiante generatoras.  These are produced solely by the ColonyHub.
* MKS modules become more efficient when crew based.  Crewing is not required, but can dramatically affect the performance of your MKS modules.   See 'Efficiency' below.

**Mission Objective:**
* Land our MKS Modules at our Colony site
* Connect all modules
* Begin creation of ConstructionParts through mined resources
* Enable the use of MKS modules via the ColonyHub's Control generator

At mission completion, you will need to have the following generators operational:
* The Construction generator of the ConstructionHub.  We'll need the ConstructionParts to bring our PDU fully online, and for our next modules
* The Command generator of the ColonyHub.  This makes PunchCards that all MKS modules consume to remain operational.
* The PDU's generator.  This will provide our power and recharge our batteries.

Note that for the rest of this walkthrough, you will also need to do periodic supply runs of ColonySupplies and Life Support supplies (Food, Water, Oxygen) until you can produce those resources yourself.

**Efficiency and Crew/Ship Placement**
Part of MKS's depth is that how you arrange your colony and the workers in the colony can have a dramatic effect on production.  Each module will have an overall efficiency that is a function of how many Kerbals are not only in the colony, but actively working in that module, but also workspace to Kerbal ratio, number of Kerbals, etc.  In short:

* Efficiency is capped at 250%
* A Kerbal can take advantage of, at max, two Crew Capacity
* A module is more efficient if Kerbals directly crew it versus just having Kerbals in the ship
* The more active generators you have, the more Kerbals you will need to maintain efficiency
* You can turn off generators to increase efficiency
* You can cap a generator at 100% to prevent using too much power
* Kerbals will not travel to disconnected ships to work.  This can help efficiency by disconnecting less critical systems (i.e. the Terraformer) or those where time is less of an issue (i.e. the Contruction Hub) while concentrating manpower on more critical modules (like the Kerbitat and Greenhouse).
* Smarter Kerbals will yield more efficiency, stupider Kerbals less.  a rule of thumb is that a Kerbal with zero stupidity will yield the same efficiency bonus as two Kerbals with maximum stupidity.
* With Proximity Logistics (See Mission 4 below), you can share resources between ships.

**A word on power:**
If you find that you are draining power too quickly, you may want to turn the Governor feature on your generators that are operating at over 100% efficiency.  Efficiency is a function of Kerbal intelligence and placement, and can result in an increased generator conversion rate of up to 250%, including consumption of resources like power.

### **Mission 4:  Agriculture** ###

The goal of this mission is to put in all of the pieces to build our infrastructure for agriculture.  We'll be bringing in the greenhouses next, but there will be plenty of work to be done to get our Colony ready for farming.  We'll also show our first example of Proximity Logistics!

**Mission Preplanning:  Resources**
In order to support farming, we need Enriched Soil.  This represents the nutrients our plants need, and the soil beds we'll need to support bacteria, earthworks, etc. to rejuvinate those nutrients.  Enriched Soil can either be shipped in (which in some cases may make sense), or created in-situ by combining compost, water, and substrate.  As noted above, water can be hauled, mined, or converted from Kethane or LFO.  For our tutorial, we'll be converting some leftover fuel into water.

**Construction Crews**
As you add a second base, you will quickly begin to have issues with efficiency, since even two very smart Kerbals quickly become less effective as you add additional sub-bases and modules.  At this point, you will need to begin making choices - do you add more Kerbals at the cost of more life support supplies, or juggle two Kerbals between modules, sacrificing build time.  The choice will really depend on how fast you want your colony operational, and the logistical cost of transporting and supplying Kerbals.  

**MKS Payload**
* 1 Agriculture Storage Hut (NOT inline - the jumbo one with the red cap!)
* 1 Supply Storage Hut (NOT inline - the jumbo one with the red cap!)
* 1 Terraformer
* 1 BioLab (Tweak this to have 50 EnrichedSoil!)
* 1 Water Converter
* 1 Power Distribution Unit (PDU)
* 1 Kolony Control System (Antenna)

You may also want to stock up on ColonySupplies while you are at it, just be wary of weight, as supplies are heavy.  Also, ensure you will be landing with at least 250 each LFO/Oxidizer to use the Water Converter (more is always good, we'll need more water later).  And as always, consider power usage.  We needing all of these modules operating at once, but it will cost us time, so consider adding supplemental solar power.

**Constructing your new Colony Modules**

Your new modules, once landed, will not be functional.  This is because most MKS modules require ConstructionParts to operate.  These are a non-consumed resource, meaning that once the appropriate amount is installed in the module, they will not be consumed.  You will use your previously landed ConstructionHub to create ConstructionParts.  

To outfit a new MKS Module:
* Mine enough Ore and Minerals to make the required ConstructionParts
* Create enough ContructionParts to completely fill the module you are outfitting (usually 750, but some modules - like the greenhouse used in our next mission - only need 500)
* Transfer the ConstructionParts to the empty MKS module (your generators will now be active).

**Proximity Logistics**
It can sometimes be problematic connecting very large bases.  MKS supports the autonomous transfer of resources between Logistics-enabled modules.  In MKS, this includes Supply Huts and the Kolony Control System.

* Each Logistics Module has a goal of how many parts it wants to keep on hand.
* Logistics Modules are either Distributors (they try to trade resources) or Containers (they just give their stuff away).  The Inline and RoverBox models are the Containers, the red-topped Supply Huts and the Kolony Control System are Distributors.  We'll be using Distributors on this mission.
* A Distributor will try to take resources from Containers or other Distributors if it falls below it's goal.
* Goals are measured at the part level, not the ship level.  

What you will notice, once you drop your Mission 4 supply modules close to your Mission 3 base, is that while not connected, you will see ConstructionParts suddenly appear in the Mission 4 Supply Hub.  This is Proxy Logistics in action, and as you transfer those ConstructionParts out to your Mission 4 modules, your hub will keep trying to meet it's goal number by pulling from other Proxy Logistics modules.

**Creating Enriched Soil**

We will need another 750 Enriched Soil for our next mission, which means we'll need water, compost, and substrate.  To get this, you will need to use your newly landed modules and their generators.
* The BioLab takes in substrate and water, and produces waste water, CO2, and compost.  Note that the BioLab has two operating modes - we want Compost not BioMass.
* The Water Converter can convert Kethane+Oxygen or LFO into water.  We'll be using the LFO option in this tutorial.
* The Terraformer takes in Substrate, Compost, and Water via the Cultivate generator and makes EnrichedSoil.
* The Terraformer can also take in WasteWater and convert it back to Water using the Purify generator.

**The Kolony Control System**
Note that there is no ColonyHub in this mission, yet as noted in Mission 3, we need PunchCards to operate.  The Kolony Control system is a Proxy Logistics Distributor that can bring in PunchCards from a nearby ColonyHub, saving us the effort of shipping additional hubs to our Colony, provided we have the PunchCard capacity (25 per day at 100% efficiency).

**Mission Objective:**
* Land all Mission 4 Modules and create a secondary connected base within 100m of your Mission 3 base.
* Use your ConstructionHub's Construct generators to create ConstructionParts for all of your landed MKS modules
* Enable MKS module generators to begin producing Enriched Soil (we will need this for Mission 5)

**Challenge**
Experiment with efficiency and watch how Kerbal placement affects these numbers.  Note that you will have to start/stop a generator to recalculate the efficiency ratings (they are also reset on load). 


### **Mission 5A:  Life Support** ###

For this mission, we will transition from needing to haul in our Life Support supplies to a being able to produce these locally.  We'll still need to haul in our Colony Supplies for now, but we're another step closer to self sufficiency, and keeping a colony supplied with ColonySupplies is a lot more fuel efficient (to the tune of having to ship about half the mass) than shipping life support supplies.

To provide Life Support for our colonists, we will need three things:  Oxygen, Water, and Food.

We can use the Purify module on the Terraformer MKS module to clean our water.  The Greenhouse can provide Oxygen, and Biomass that can be used by a Kerbitat to make food.  We'll also need power to supply the modules, and storage for both building materials and for our supplies.  Like Mission 4, we will wire everything up using Proximity Logistics.

**MKS Payload**
* 2 Kerbitat Modules
* 2 Greenhouse Modules
* 1 Agriculture Storage Hut (NOT inline - the jumbo one with the red cap!)
* 1 Supply Storage Hut (NOT inline - the jumbo one with the red cap!)
* 1 Power Distribution Unit (PDU)
* 1 Kolony Control System 

As before, you may also want to stock up on ColonySupplies and life support while you are at it.

**Life Support**

You will need to enable the following generators for Life Support.  When operating in unison, these form a closed loop:
* The Terraformer's Purify generator converts WasteWater to Water
* The Greenhouse's Greenhouse generator convers CarbonDioxide, Water, and Compost into BioMass, WasteWater, and Oxygen.
* The Kerbitat's Composter generator converts Waste into Compost.
* The Kerbitat's Habitat generator converts Biomass into Food.

**Mission Objective:**
* Land all MKS modules near your Colony and, like Mission 4, create a new series of connected modules separate (but within 100m) of your other two bases.
* Use your ConstructionHub's Construct generators to create ConstructionParts for all of your landed MKS modules
* Enable MKS module generators to begin producing Life Support supplies for your Kerbal crew
* Confirm Life Support is operational by timewarping.  Your Water, Food, and Oxygen levels should remain static.

**Challenge**
Given the constraints of efficiency, arrange your Colony in the most efficient way that ensures you have maximum efficiency on the Kerbitat and Greenhouse.  At this point. most of the other modules can either be turned off (i.e. construction), or operate at a reduced capacity (water purification, control).  Bear in mind that since hitting these numbers will consume a lot of power, you will likely need to add a second PDU.

### **Mission 5B-5X:  Colonization** ###

At this point, you will have all of the basics for life support, but still require Colony Supplies.  You are also likely running into efficiency issues due to a lack of Kerbals.  For the next series of missions, continue to deploy sub-bases matching the profile of Mission 5A until you have enough to support ten Kerbals.  The number you will need will vary based on Kerbal intelligence and how you allocate them, as well as what modules you leave active.  A reasonable goal would be to accomplish life support for ten Kerbals with only one more mission.  An impressive (Scott Manley mode) goal would be to do this with just the single pod from Mission 5-A.


### **Next Steps - Self Sufficiency** ####
The next step in colonization will involve making your colony completely self sufficient - i.e. allow it to manufacture it's own supplies.  To do this, you will need to set up a supply chain that can convert your raw materials through the manufacturing process and onto finished goods.  Additional walkthroughs will be created for this, but in the interim you can get a feel for the modules required (ten in all, plus three new specialized supply hubs for Proximity Logistics) by viewing the Wiki page on Manufacturing.

Lastly, with the addition of a recycler, you can convert your recyclable refuse into it's component metals, polymers, and chemicals for reuse in the manufacturing process.  Once in place, you will no longer need to harvest raw materials, thus making your colony completely enclosed.