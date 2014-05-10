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

_**For our scenario, we will place our colony on the Mun, centered on a Metal/Ore hybrid deposit.  We will have to ship in our substrate and water for agriculture from a secondary site.**_

### **Mission 2:  Pioneer Colony Construction** ###

**Mission Preplanning:  Colony Planning**

Before we begin construction, we'll want plan out all of the structures we will need to support our Colony.  To faciltiate this, an MKS worksheet is included in the GitHub repo.  Our end-game is to have all of the stuff we need to be 100% self sufficient and support our colony of 10 Kerbals.  To keep things simple, we'll build up our Colony in phases.  As you become more comfortable with MKS, you may change your mission planning to aim for optimum efficiency, faster build times, etc.

For our first colonization mission, we'll focus on our initial site and add in all of the modules needed to build ConstructionParts.  These parts are required for almost all of our MKS modules, and can be built with a ConstructionHub.  The ConstructionHub is one of the few modules (others include the ColonyHub, and (to a limited extent) the PDU) that do not require ConstructionParts to operate.

**Mission MKS Payload (May require multiple launches):**
* 1 ColonyHub
* 1 ConstructionHub
* 1 Mining Storage Unit (either Jumbo or Inline)
* 1 Supply Storage Unit (either Jumbo or Inline)
* 1 Power Distribution Unit (PDU)

**Other Equipment:**
* Pioneer Crew (Two Kerbals)
* Drilling unit (All Kethane drills have been modified to also mine Ore/Substrate/Water/Kethane)
* Life Support (Enough to support our crew for 500 days)
* ColonySupplies (A 500 day supply, or 100 units with this MKS payload)
* Connectivity (KAS, Docking Ports, etc.) to ensure all four MKS modules above are connected.
* Power (The PDU should be able to support our initial colony, but having supplemental solar power can help, especially in mining operations)

**Mission Objective:**
* Land our MKS Modules at our Colony site
* Connect all modules
* Begin creation of ConstructionParts through mined resources

At mission completion, you will need to have the following generators operational:
* The Construction generator of the ConstructionHub.  We'll need the ConstructionParts to bring our PDU fully online, and for our next modules
* The Command generator of the ColonyHub.  This makes PunchCards that all MKS modules consume to remain operational.
* The PDU's generator.  This will provide our power and recharge our batteries.

Note that for the rest of this walkthrough, you will also need to do periodic supply runs of ColonySupplies and Life Support supplies (Food, Water, Oxygen) until you can produce those resources yourself.

**A word on power:**
If you find that you are draining power too quickly, you may want to turn the Governor feature on your generators that are operating at over 100% efficiency.  Efficiency is a function of Kerbal intelligence and placement, and can result in an increased generator conversion rate of up to 250%, including consumption of resources like power.

### **Mission 3:  Life Support** ###

For this mission, we will transition from needing to haul in our Life Support supplies to a being able to produce these locally.  We'll still need to haul in our Colony Supplies for now, but we're another step closer to self sufficiency, and keeping a colony supplied with ColonySupplies is a lot more fuel efficient (to the tune of having to ship about half the mass) than shipping life support supplies.

To provide Life Support for our colonists, we will need three things:  Oxygen, Water, and Food.

We can use the Purify module on the Terraformer MKS module to clean our water.  The Greenhouse can provide Oxygen, and Biomass that can be used by a Kerbitat to make food.

**MKS Payload**
* 1 Kerbitat Module
* 1 Greenhouse Module
* 1 Terraformer Module 

Also, ensure that the greenhouse is tweaked to have 500 EnrichedSoil.  You may also want to stock up on ColonySupplies and 200 Water while you are at it, just be wary of weight, as EnrichedSoil is fairly heavy.  An alternative would be to create your own EnrichedSoil in-situ, although unless you land on a supply of Substrate and Water, it may not be worth shipping resources cross-planet except on low gravity bodies like Minmus.

Since the modules above can support up to three Kerbals with Life Support supplies, assuming they have access to electricity and ColonySupplies, send a single Kerbal as the crew for this mission, bringing your total on Duna to three.

**Efficiency and Crew/Ship Placement**
Part of MKS's depth is that how you arrange your colony and the workers in the colony can have a dramatic effect on production.  Each module will have an overall efficiency that is a function of how many Kerbals are not only in the colony, but actively working in that module, but also workspace to Kerbal ratio, number of Kerbals, etc.  In short:

* Efficiency is capped at 200%
* A Kerbal can take advantage of, at max, two Crew Capacity
* A module is more efficient if Kerbals directly crew it versus just having Kerbals in the ship
* The more active generators you have, the more Kerbals you will need to maintain efficiency
* You can turn off generators to increase efficiency
* Resources can transfer between ships on the ground within 100 meters - _even if they are not connected!_
* Kerbals will not travel to disconnected ships to work.  This can help efficiency by disconnecting less critical systems (i.e. the Terraformer) or those where time is less of an issue (i.e. the Contruction Hub) while concentrating manpower on more critical modules (like the Kerbitat and Greenhouse).
* Smarter Kerbals will yield more efficiency, stupider Kerbals less.  a rule of thumb is that a Kerbal with zero stupidity will yield the same efficiency bonus as two Kerbals with maximum stupidity.

**Challenge**

Given the constraints shown above, arrange your Colony in the most efficient way that ensures you have at least 150% efficiency on the Kerbitat and Greenhouse (with that stat you can support your three Kerbals).

**Constructing your new Colony Modules**

Your new modules, once landed, will not be functional.  This is because most MKS modules require ConstructionParts to operate.  These are a non-consumed resource, meaning that once the appropriate amount is installed in the module, they will not be consumed.

You will use your previously landed ConstructionHub to create ConstructionParts.  It can do this via two generators.  The first, Construct, is slower but requires no ConstructionParts.  the second, Rapid Construction, requires you to leave at least 750 ConstructionParts in your ConstructionHub,

To outfit a new MKS Module:
* Mine enough Ore and Minerals to make the required ConstructionParts
* Create enough ContructionParts to completely fill the module you are outfitting (i.e. 750 for a Kerbitat, 500 for a Greenhouse)
* Transfer the ConstructionParts to the empty MKS module (your generators will now be active).

You will need to enable the following generators for Life Support.  When operating in unison, these form a closed loop:
* The Terraformer's Purify generator converts WasteWater to Water
* The Greenhouse's Greenhouse generator convers CarbonDioxide, Water, and Compost into BioMass, WasteWater, and Oxygen.
* The Kerbitat's Composter generator converts Waste into Compost.
* The Kerbitat's Habitat generator converts Biomass into Food.

**Mission Objective:**
* Land all five MKS modules near your Colony and connect the new modules to your existing modules.
* Use your ConstructionHub's Construct generators to create ConstructionParts for all of your landed MKS modules
* Enable MKS module generators to begin producing Life Support supplies for your three-Kerbal crew
* Confirm Life Support is operational by timewarping.  Your Water, Food, and Oxygen levels should remain static.
