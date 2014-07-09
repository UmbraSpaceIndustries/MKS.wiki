## Mission 3 - Poineer Mission 
(Resource Harvesting)

Now that we have found a good source of resources, it's time to begin harvesting.  For this, we will send in our first actual MKS modules - specifically, a Colony Hub, a PDU, and a Harvester.  You can refer to the diagram below as you go through an overview of the new modules, parts, resources, and concepts.

![](http://i.imgur.com/DL7ViJV.png)

#### New MKS Module:  Harvester
The Harvester is used to gather resources from planetary crust (ore, minerals, substrate, and water) at the expense of a pretty hefty power requirement.  

#### New MKS Module:  PDU
The PDU is a very large-scale, nuclear-powered module similar to the RTG.  Unlike normal KSP parts however, the efficiency of a PDU can increase (up to 250%) or decrease (to as low as 50%) based on module efficiency (covered below).  About half of a PDU's power is automatic, the other half varies by efficiency, so you will always have some power.  For our first base, one PDU should be able to supply all of our power needs if we're careful.

#### New MKS Module:  Colony Hub
The Colony Hub serves as the centerpiece of your Colony, and you will want to have exactly one of these.  Colony Hubs produce PunchCards, a resource for measuring colony command and control, and consumed by all MKS processes.

[TODO:  Ongoing Science]
[TODO:  Planetary Logistics]

#### New MKS Part:  Tweakable Tanks
Because there are so many different resources available, and to reduce part count, MKS makes use of the FireSpitter plugin to allow texture/resource changing in the VAB, handling 38 resources accross 12 tank configurations.  Simply toggle between textures in the VAB for the configuration you'd like to use.

[TODO:  Known Issue]
There are currently two known issues.  First is interaction between FireSpitter and TweakScale - be sure to select your tank type FIRST, then change the scale.  Otherwise you may end up with quantities at the wrong scale.

Second, currently FireSpitter does not allow for the removal of resources by default, so everything has had to be overriden to be tweakable, and you will want to remove contents for certain tanks before taking off (i.e. harvested resources, waste products, etc.)

#### New MKS Part:  Module Base
To help people achieve a consistent height profile of their MKS modules and to reduce partcount, the Module Base was introduced.  This incorporates four landing struts and a central hub to attach various base connection parts to.  It can also be surface attached, allowing you to connect a hub to a radial attachment point versus just the other way around.

All Module Bases are also tweakable tanks and can store a small amount of supplies.  Use this for cases where you need a limited amount or expect limited harvesting.

Lastly, Module Bases have built in inertial dampeners that can be engaged at low speed, and will bleed off any exceess velocity.  Examples would be the case where your base 'hops' or 'walks' after leaving timewarp.  Engaging the inertial dampener will fix this issue.

#### New MKS Part:  ExpandOTubes
A marvel of technology, the expando tube is surface attachable and can be expanded on command, and will grab onto any ship it attaches to.  It's mechanic is exactly the same as the Claw included with KSP 23.5, and has the same limitiations (i.e. never bump into an active claw/expando-tube on a ship you are not controlling or you fall through the world).  [This video](https://www.youtube.com/watch?v=gFWMw2Vfxtw) shows an example of the ExpandOTube in action.

#### New MKS Part:  FlexOTubes
Sometimes you want to hook a base up at odd angles, or in situations where an ExpandOTube is not appropriate.  In those cases, use a FelxOTube.  The FlexOTube is exactly like a KAS Pipe connector, except the tube is a lot larger, as are the connection points, so it fits a lot better with the MKS aesthetic.  So use these in the same way you would use a KAS pipe to connect ships/base parts.

#### New MKS Part:  Hab Modules
(WIP)

#### New Concept:  Crew Happiness
(WIP)

#### New Resource:  PunchCards
(WIP)

#### New Resource:  ReplacementParts
(WIP)

#### New Resource:  Recyclables
Just as the Life Support system generates waste products, the repair and replacement parts consumed by an MKS module (see Concept: Repair Supplies below) leave behind waste products in the form of recyclables.  These can be turned back into refined materials and re-used via a Repair Shop (we'll launch one up in a later mission).

#### New Concept:  Technology Tiers
(WIP)

#### New Concept:  Repair Supplies
Just as Kerbals need Life Support to continue to function, most MKS modules with generators will require some kind of repair/replacement supply as part of their generator inputs.  These are small amounts, based on the technology tier of the module/generator in question.  The net is that at first, it's more work to supply a colony than to just ship lots of life support, but as the colony grows, the dependency on outside supply gradually drops, until the colony is mature enough to build their own advanced parts and technology on-site.  At that point, the colony can enter a fully closed loop, with recycled materials being used to make more repair/replacement parts.

#### New Concept:  MKS Generators
(WIP)

#### New Concept:  Efficiency
(WIP)

#### New Concept:  Generator Governors
Sometimes, you may not want to operate at full efficiency.  An example would be when operating a converter, or generating PunchCards, where the excess resource generation is wasted (but you still pay the price in ElectricCharge).  In those cases, you can turn on the 'Governor' feature of an MKS module via the context menu.  This will cap a module's efficiency at 100% regardless of crew placement, etc. - this excess capacity is lost, meaning you do not gain efficiency in other modules if you turn on governors.  It's purpose is primarily power management.

#### Mission Payload
* 1 Colony Hub with Life Support Module Base
* 1 PDU with Waste Module Base
* 1 Harvester with Repair Parts Module Base
* 1 Storage Tub (The red capped one, not the inline one) - Mining with Repair Module Base
* 1 Storage Tub (The red capped one, not the inline one) - Life Support with Repair Module Base
* 2 Kerbals with very low stupidity (this matters for efficiency) to pilot the Colony Hub

Tweak all storage units and Module Bases down to zero, except for ReplacementParts, Oxygen, Food, and Water, or you may have difficulty launching due to the weight.

### Mission Objective
Establish an outpost using the modules above (multiple launches may be required)


### Tips
* Use KAS pylons with wheels attached, and attach the pylons to the modules you need to move around.  You can then drop them in with a sky crane and, using ExpandoTubes, move them into position.
* Set these pieces up as subassemblies to make setting up future launches easier
* Use the Governor feature of the Colony Hub to keep power usage down, since you don't need it operating even close to full capacity at this phase.
* If you are running short on power, turn the lights off.  The PDU with 250% efficiency (make sure a Kerbal is inside) should be able to power your entire colony even with all four extractors running.
* [(VIDEO)](https://www.youtube.com/watch?v=gFWMw2Vfxtw&feature=youtu.be) Example of connecting modules with ExpandOTubes, wheels, etc. including adjusting the Expando's to free pivot and counter base wobble.
* Module Bases have built in inertial dampeners that can be engaged once landed!  This will help kraken-proof your base, and prevent bouncing, wobble, etc.

### An example of a completed base

![](http://i.imgur.com/T29Qo5T.png?1)

