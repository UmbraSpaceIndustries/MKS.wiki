
* [Current](#current)
 * [Inflating Ranger Modules](#inflating-ranger-modules)
 * [Adding the MKS KSPedia](#adding-the-mks-kspedia)
 * [Resource Conversion Charts](#resource-conversion-charts)
 * [Changing Converters](#changing-converters)

* [Legacy](#legacy)
 * [MK-V Ag Module won't load](#mkvag)
 * [1.25m Nuclear Reactor won't load](#nuk125)
 * [Tutorials are outdated, where do I start?](#tutorialsoutdated)
 * [How does efficiency work on disconnected bases?](#disconnectedefficiency)
 * [Can I use UKS without the other packaged mods like Firespitter?](#modrequirements)
 * [Why does my EC drop so fast?](#ecdropping)
 * [Is there a possibility to temporarily (or in a config file) disable the "Scrap part" and the "Salvage part" buttons on the action menus for every part when a Kerbal is on EVA?](#scrapParts)
 * [How to do I connect these modules together?](#connectingmodules)

---

# <a name="current">Current
_These questions apply to releases after and including MKS 0.50_
## Inflating Ranger Modules

_Q: I have Ranger module "x" attached to my base, but I don't see a way to inflate it._

A: See [[Parts: Ranger Series]].  Inflatable Ranger modules have to be opened by a Kerbal on EVA.  They also require a specific amount of `MaterialKits`, `ElectricCharge`, and possibly `SpecializedParts`.  The specific resources and amounts are shown in the VAB or SPH in the part description in the "USIAnimation" section.

##Adding the MKS KSPedia

_Q. I hear there is a way to see more about MKS in the KSPedia.  How do I get that?_

A. For now, drop the [asset file](https://github.com/dboi88/USI-MKS-KSPedia/raw/master/MKS%20KSPedia/AssetBundles/mkskspedia.ksp) anywhere in the Gamedata folder.  It was included in 0.50.8 but installs incorrectly.  It should be corrected in the next MKS release.

##Resource Conversion Charts

_Q. Is there a chart that shows the processes for converting resources?_

A. The [[Resources]] page has the [Resources Flowcharts](https://github.com/BobPalmer/MKS/wiki/Resources#resource-conversion-flowcharts) which includes a [graphical flow chart](https://github.com/BobPalmer/MKS/wiki/Resources#resource-conversion-flowcharts) showing all conversions as well as a link to a [slide show](https://docs.google.com/presentation/d/1MF9iXJfcId5jF0TCA_gln0vcCXHmlHQK_Y83DvOLBvE/pub?start=false&loop=true&delayms=3000) showing the individual conversion processes and parts that are involved.

##Changing Converters

_Q. I see an option to change a converter for a module that says "B1 Cultivate(S)=>Cultivate(D)". What exactly does that mean?_

A. Most ranger parts can only be one kind of a converter at a time. If you want to change from one kind of converter to another, you have to "re-tool" all of the machines inside. So, the part before the arrow ("=>") is showing what mode the part is currently in (in this example, a substrate-based cultivator) and part after the arrow shows what the next option is (in your example, a dirt-based cultivator). Clicking on the previous and next B1 buttons will change the second part based on the available options. When you have the desired new second part, click the first button.  Note that in the VAB/SPH, clicking this button changes it for free, but any changes made after it has been launched will cost material kits.

---

# Legacy
_These questions related to the releases prior to MKS 0.50.  They may no longer be applicable._

## <a name="mkvag">The game won't load the MK-V Ag-Module and freezes

You have outdated Kolonization Core, which is causing a compatibility issue with TAC-LS.  Download KSP-AVC, or just get the latest Kolonization Core from [here](https://github.com/BobPalmer/Kolonization/tree/master/FOR_RELEASE).

##<a name="nuk125">The game won't load the 1.25m Nuclear Reactor and freezes

This is caused by config files from USI mods and NFE. Delete the NFE config file in the ReactorPack folder found inside the UmbraSpaceIndustries folder to resolve this. USI to NFE compatibility is provided by a config in NFE itself, so USI's is redundant. 

## <a name="tutorialsoutdated">Tutorials are outdated, where do I start?

There are no completely up-to-date tutorials yet, but you can check out the [[Home]] page that lists the various reference documentation in a more organized fashion.  Also try the [[New-Mechanics-Introduction]] for an overview of what this mod adds.

## <a name="disconnectedefficiency">How does efficiency work on disconnected bases?

[Quoting RoverDude](http://forum.kerbalspaceprogram.com/threads/79588?p=2053941&viewfull=1#post2053941): Efficiency Parts work disconnected, as does living space.

## <a name="modrequirements">Can I use UKS without the other packaged mods like Firespitter?

They are intentionally packaged. Removing them will cause you troubles.

For example [Firespitter's absence will flat out break your right click menus](http://forum.kerbalspaceprogram.com/threads/79588?p=2176777&viewfull=1#post2176777).

## <a name="ecdropping">Why does my EC drop so fast?
The EC usage listed in the VAB is for a 100% efficiency reaction. As efficiency can go above 100% the EC demand can also increase. This means solely solar-powered stations will be difficult to maintain. Not focusing your station unless it is in sunlight, and leaving your station before it enters a shadow could help. Really, though, you should be running a PDU as soon as you unlock the tech.

## <a name="scrapParts">Is there a possibility to temporarily (or in a config file) disable the "Scrap part" and the "Salvage part" buttons on the action menus for every part when a Kerbal is on EVA?
It's possible to remove the file GameData/UmbraSpaceIndustries/Kolonization/ScrapParts.cfg. If you want to keep it for later, just rename it to ScrapParts.cfg.bak. ([See forum post](http://forum.kerbalspaceprogram.com/threads/79588?p=2228226&viewfull=1#post2228226))

## What kind of modules are Mark V?

Mark V modules are designed to get you quickly started on new bases. Later they act as efficiency parts for other modules, so they're still worth the effort in the long run.

## What will the Mark IV modules be like?

Mark IV are still not available, maybe in a future release.

The Mk-IV components will be largest MKS/OKS parts, with both ground and orbital configurations. They consolidate a lot of the functionality normally spread across several of the MK-II/III components and generally have greater efficiencies at the cost of a very large form factor. These are 5m components, fit in flaired 5m fairings, and will definitely require either Extraplanetary Launchpads or a 5m launcher parts pack to move into position. [(RoverDude)](https://docs.google.com/document/d/1vHIc5zvvkjuEILrF46pcRono2ztzUhAkDAQldvzoatk/edit)

## Do I need Mark V modules in order to have Mark III ?
Short answer: yes.

Long answer: you may end up running an extremely inefficient Mark III module. See more details in [this post](http://forum.kerbalspaceprogram.com/threads/79588?p=2053367#post2053367)

## How can I replenish machinery and enriched uranium in disconnected bases

Over time moving parts will begin to break down and even the PDU will start to run out of fuel. New machinery and enriched uranium can be shipped from Kerbin or can be made on site with the Fabrication module and the Nuclear Processor respectively. If the base is disconnected, the items can't be installed by the pilot manning the logistics rover. An engineer will have to EVA to the module in need of maintenance. Right click on the part and choose perform maintenance and machinery (or enriched uranium) will be pulled from storage in range and added to the part. 

**NOTE:** It is believed depleted uranium is moved to the Nuclear Processor the same way.

(thanks on HarlyKin for contributing for the answer on [this post](http://forum.kerbalspaceprogram.com/threads/79588?p=2094753#post2094753) )

## How do I get a base started?

There's enough freedom so you can find your own way.

An absolute basic ground base is this. Power generation, a MK-V Koala Colony Hub along with a MK-V Agricultural Module, and a MK-V Habitation Module. That's a basic base with life support recycling, but it likely it wont last long at all. (thanks [Hevak](http://forum.kerbalspaceprogram.com/threads/79588-1-0-4-USI-Kolonization-Systems-%28MKS-OKS%29-%280-31-6%29-2015-07-29?p=2122976&viewfull=1#post2122976)

See link for [Admac's suggestions](http://forum.kerbalspaceprogram.com/threads/79588-1-0-4-USI-Kolonization-Systems-%28MKS-OKS%29-%280-31-6%29-2015-07-29?p=2111475&viewfull=1#post2111475)

OakTree42 created a [twitch](http://www.twitch.tv/oaktree42/c/6984079) for that.

Here's [Grumman's suggestions](http://forum.kerbalspaceprogram.com/threads/79588?p=2089737#post2089737)

1. Nom-O-Matics (15 mulch & 2 fertilizer -> 17 supplies)
This is a very simple open loop system - it uses no machinery and doesn't need to be staffed, it just converts enough mulch into supplies to increase how long you can go without being resupplied. It makes inefficient use of your mulch, but it's worth having as a backup if you need volume of production to keep up with demand for supplies.

## How can I get a space station started? 
[Grumman suggests:] (http://forum.kerbalspaceprogram.com/threads/79588-1-0-4-USI-Kolonization-Systems-%28MKS-OKS%29-%280-31-6%29-2015-07-29?p=2119024&viewfull=1#post2119024)
Send up an Aeroponics, a Kerbitat, solar arrays, and storage space for Supplies, Mulch and Organics.

This is an open loop system that requires input of Machinery and either Fertiliser or Organics.

## Proxy Logistics and Logistics Rover

You have logistics at different ranges: short range logistics, proxy logistics, orbital logistics. 

1. Short range logistics work with MK V parts, you need a rover, it will shuffle resources among Kontainers and ILMs in order to keep all Kerbals and all converters supplied. You have no need to connect the vessels via pipes, but you need local storage (ILM or Kontainer) for all needed resources. Technically it doesn't even need wheels, just sit your pilot there and let it do the "driving". Range: the rover must be <150m from the base, and can pull resources from 750m around the rover. There's no limit to the amount of resources one rover can transfer.
2. Proxy logistics works with large ILMs and just keeps resources balanced among them. Range: 2km
3. Orbital logistics make use of a Logistic Hub and allow to transfer resources within the SOI (orbit to surface, surface to surface, orbit to orbit etc.)

[Quoting RoverDude](http://forum.kerbalspaceprogram.com/threads/79588?p=2074903#post2074903): Proxy Logistics only works between MK-II ILMs. To get stuff to a Mk-V you need a logistics rover. 

Logistics rovers need a pilot on board and be under 3Tons in order to do its job. They will move resources that are consumed by any MKS converter, as well as food (USI or TAC). It needs EC, either from solar panels, RTGs and similar devices, or from a nearby disconnected PDU or equivalent (if it's manned by an Engineer).

Design your storages so converters can cover about 5h of production without shuffling resources around (remember to calculate using efficiencies and scale accordingly). This is to make sure everything will run smoothly when time warping.

[Quoting HarlyKin:](http://forum.kerbalspaceprogram.com/threads/79588-1-0-4-USI-Kolonization-Systems-%28MKS-OKS%29-%280-31-6%29-2015-07-29?p=2112633&viewfull=1#post2112633) If you have a rover under 3 tons with a pilot within range supplies will be moved in a just in time fashion until you build up your amount. You can check this is working by looking at the life support monitor (button is in the stock toolbar on the right). You will see the modules without supplies will stay at 0 to -5 sec of supplies then pulse back up. This is fine and normal. 

See this page for [a visual representation of ranges](https://github.com/BobPalmer/MKS/wiki/Logistics#comparison-of-the-ranges)

## What's the best way to get specialized parts from scraping?
If you're trying to scrap things to be reused on an inflatable workshop and get a message saying you ran out of space, try adding ILMs or Kontainers to the base that is doing the scraping. Built-in storage doesn't count.

Remember you can't produce specialized parts, so it may be worth the effort.

## How do I use Extraplanatary Launchpads (EL)?
Install EL as usual, then remove all parts except the stakes and the mallet, there's no equivalent for them. 

The Pioneer can replace the survey station, and you have bigger versions dedicated for producing new ships: the mobile launchpad or orbital shipyard. Although they're made available from MKS mod, you'll still need to install EL in order to access the building menu.

The mobile launchpad and orbital shipyard can be built but will only start working after you install EL. Until then you won't be able to see the needed actions from the right click menu.

EL efficiencies are still per connected vessel, and EL converters are not able to pull resources using the Rover since they're not MKS (not sure about EC, but I bet they won't get transferred as well). So the simplest approach would be to have a Fabricator directly attached to it, so you benefit from their rocket parts storage as well as their efficiency bonus.

Also there's no equivalent of a recycle bin.

## I can't get the Regolith sifter to extract resources, I get a "Mineral Harvester: insufficient..." message, yep the window cuts it off
This [forum post](http://forum.kerbalspaceprogram.com/threads/79588?p=2061716#post2061716) discusses that in the sifters description it requires a deposit of 2.5% or greater


## Help! My (insert module here) isn't working!

To troubleshoot any MKS module, you should start by right clicking on the module and examining the information provided in the right click menu. Near the top will be the reactions currently enabled in the module, along with their status. The headings below address the various error messages the MKS system will give.

Alternatively, go through the following checklist:

* Are all of my modules connected? (KAS pipes, MKS/OKS tubes, and docking via docking ports are all valid connections)
* Are the [[necessary inflatables|FAQ#no-habitationagricultural-module]] attached and inflated?
* Are all the [[required resources|FAQ#not-enough-insert-a-given-resource-here]] for the reaction present?
* Is there storage space for the resources required for the module? (e.g. The Kerbitat and Aeroponics use Biomass and Compost but do not have storage for them!)
* Are you using [[high star engineers and scientists|FAQ#kerbal-experience-and-skills]]?

If you can confirm that you have done all of the above, and the system still isn't working, consider taking your problem to the [[forums|http://forum.kerbalspaceprogram.com/threads/79588]]. (Remember to include your error_log.txt and screenshots if possible. It helps a lot!)

***

### Not enough (insert a given resource here)

The module is lacking a specific resource. Make sure that you have enough the necessary resources available on the station or base.

**NOTE:** Some resources, such as [[Machinery|Resources#res-machinery]] are not converted; however, they are required, and they *cannot be shared between simultaneously active modules.* E.G., if I have a one module that requires 350 Machinery to operate, and another that requires 350, I will need 700 total if I wish to have both modules active simultaneously at 100%. 

However, modules with multiple reactions on the same module will not require separate quantities of the non-consumable resources to function. I.E., if a module has two reactions on a module which require 350 Machinery, I will still only need 350 Machinery stored in the module if I activate both reactions at the same time. (Not 700)

With full machinery, a reaction can run up to the efficiency number. With less than full machinery, the reaction will run up to a percentage of the efficiency number. If you have full machinery, and the reaction is less than the efficiency number, that reaction is not at full capacity, and you have headroom up to the efficiency number.

## Kerbal Experience and Skills

Kerbal Experience and Skill affect how much work each Kerbal can do. Each skill has a base rate (pilots = .5, scientists = 1, engineers 1.5) multiplied by 1/2 the number of stars they have, with a minimum of .05. 

A 5 star engineer is worth 3.75, a 3 star scientist is worth 1.5, a 0 star pilot .05.

A base with four 0 star pilots will rapidly devolve into a fraternity house. A base with four 5 star engineers will be so clean you could eat snacks off the floor.

MKS/OKS currently does not utilize the Courage or Stupidity ratings, however EL does factor Stupidity and Skill in the Productivity and Vessel Productivity calculations. Hire any Scientists and Engineers with Stupidity < .25 you see in the Astronaut Complex. For best Productivity, place the Engineers and Scientists in Mk3 Modules.

**NOTE:** This makes it dangerous to test a base in Sandbox mode with L5 Kerbals and bring it into a Career game with less experienced Kerbals. Design the base in Sandbox, import it into Career, and test it on Kerbin's surface before launching/assembling/sending to Duna.

## How many Kerbals can fit in a station?

This is a difficult question to answer a priori because of the large number of variables. The best and recommended way is to start small and work your way larger, but who has time for that?

A good rule of thumb is that every EXTRA habitat and agriculture inflatable beyond the first adds that much more capacity to the base. This leaves extra capacity for [[catching up|FAQ#catching-up]] reactions when the station is brought in-focus after long times away. So if you want an OKS base to hold 10 Kerbals, start with 2 hab rings (10 Kerbals for each additional) and 3 agriculture domes (5 Kerbals for each additional). Make sure you have at least level 1 engineers in the Kerbitat and Aeroponics. The extra reactions will also require power from the PDU and more punchcards from the C3, so you might need 1 Kerbal in each but for a small base population you can get away with leaving the PDU and C3 empty (empty you get 25% efficiency).

If you have higher-star engineers, you can get away with less inflatables, but remember the inflatable efficiency boost is a flat number, but the efficiency provided per Kerbal depends on the ratio of workspaces to Kerbals and number of running reactions. You don't want starting up your fuel refinery to suddenly make your Kerbitat fall behind! Or the arrival of a bus full of 0 star pilots getting in everyone's way (lowering workspace/Kerbal ratio).

To understand how close to capacity you are running, compare the Efficiency number vs the reaction number after you have completed [[catching up|FAQ#catching-up]] reactions. If the reaction number is the same as the efficiency number, you are at or above capacity. Increase inflatables, get better Kerbals (experience or skill), or start drawing straws.

Remember

* Don't mix OKS and MKS inflatables!
* Each inflatable adds its rating *beyond the first*
* OKS hab ring = 10 Kerbals
* OKS ag module = 5 Kerbals
* MKS/OKS inflatables = 2 Kerbals
* Kerbal skill and experience matters
* Elbow room matters - an inflatable workspace provides room other Kerbals can use (an empty Mk3 provides 5!)

## Catching Up
(WIP)
When off-focus, reactions don't actually occur continuously. Every 6 hours, Kolonization processes the backlog. Because it can't do all the reactions simultaneously, this might leave some intermediate products since they weren't available for later processing steps until after the background processing completed. To make sure your base runs effectively, you need to have at minimum, storage for 6 hours of each stage of intermediate products.

Focus your base periodically to check in on the reactions and intermediate storage. Start with 1 day, and increment as you feel comfortable. Use Kerbal Alarm Clock to create a periodic alarm that resets when it triggers.

Because of the 6 hour cycle, it might appear that your base isn't processing intermediate products, or that it always has some intermediate left over. This is normal because of the 6 hour cycling and the need for intermediates to be created for the next cycle. 

For example, starting with a fresh base, the Kerbitat cannot make more food in the first 6 hours off focus because there is no Biomass to source from. After the first 6 hours, there will be Waste. The next run in 6 hours will turn that into Compost. 6 hours after that, the Aeroponics will turn that into Biomass. And 6 hours after that the Kerbitat will turn it into food. 

When you refocus your base, your reactions will run at full efficiency to catch up with the items not processed while off-focus. As long as your reactions are showing the intermediates dropping, your base should be fine.

Remember
* If your base while focused shows all intermediates at zero, or dropping, you are fine.
* Keep enough storage of intermediate products for at least 6 hours of production/consumption
* It is normal for a re-focused base to have some intermediates.

## <a name="connectingmodules">Great mod, but how to do I connect these modules together?
There are three ways to connect the modules together:

1. Install Kerbal Attachment System (augmented with Kerbal Inventory System), and use Flex-O-Tubes (re-textured KAS pipes). Attach one Flex-o-tube to the first module, right-click it and select Link, grab a second Flex-o-tube, attach it to the second module, select Link (range is 30ish meters). The link created is a *hard* link - so no moving modules etc. around after linking. If your base bounces, recommend unlinking all FoTs and then re-linking once all the modules have settled. 

Example:

`(Module) -> FoT........FoT <- (Stationary module, on wheels or skycrane)`

`Kerbal on EVA connects using right-mouse-button menu Link option on both FoT`

2. Use Expand-O-Tubes. These are essentially modified Klaw grabber arms. When using these, put the EoT on the mobile part of the base, and approach the stationary part. Do *not* connect to an already expanded EoT on a non-focused vessel, or KRAKEN (i.e., don't put the EoT on the stationary part of your base, or else you will have to run at it with the mobile part, and switch to the stationary before contact). 

Example:

`(Module)........EoT <- (Module on wheels or skycrane)`

`.......................(this module is focused vessel)`

3. Use Kerbitrail Docking Ports (re-textured docking ports). Use the Kerbitrail Kolony Tubes to extend the DP reach, and then just dock like in stock. Will require one on the stationary part of the base, and one on the mobile part of the base. 

Example:

`(Module) -> KDP........KDP <- KKT <- (Module on wheels or skycrane)`

`Approach and dock like a typical docking - make sure ports are same height!`

And a fourth "option":

4. Design the whole base in the VAB/SPH, and use the C3 and Extraplanetary Launchpads’  Rocketparts to build the whole thing. If you have a Logistics Hub, you can deliver RPs to the C3 without manual docking. Be sure to place proper Punchcards-carrying antennas on the C3 and the new base, so they can share punchcards; solar panels for EC generation, and a few life support containers (supplies and wastes) on the C3 so the Kerbals there can survive in between resupply missions. 

Example:

`(C3) -> Rocketparts Container -> Supplies Container -> Gigantor + Batteries -> Antenna........Antenna <- (Module) <- Kerbitrail Kolony Tube <- (Module) <- (etc.)`

`Deliver Rocketparts using docking, or Logistics Hub`