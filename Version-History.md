#### Version 0.22.1 - KSP Version: 0.90
* Updated USITools to fix an ILM resource bug.
* Added an USI Agency.
* Updated CRP.
* Updated Regolith to fix a biome bug.
* Fixed conversion rate of LFO on the Fuel Refinery.
* Fixed Machinery Plant's RocketParts production.
* Updated FireSpitter and MM.

#### Version 0.22.0 - KSP Version: 0.90
* Tweakscale for the radial supply tank.
* Fixed RemoteTech config.
* Updated the colliders for the ILM - This will make attaching tubes and such a lot easier.

**NOTE** that if you have ILMs that clip, you will want to correct this before installing this update!

* Added Uraninite to the Ore/Substrate drill.
* Added Uraninite as an option for the radial supply tank.
* Removed need for SpareParts from repair shop.
* Swapped recipe for SpareParts to be metal/polymers/chemicals.
* Added LiquidHydrogen to the refinery ILM.
* Added automatic SpareParts distribution to the Repair Shop (if fully manned).
* Added automatic EnrichedUranium distribution to Science Lab (if fully manned).
* New model for manufacturing modules (MKS Mark III).
* Ocagonal to 3.75m adapter.
* EL integration!
* Removed all old LEGACY parts - we need the space for more mods...
* Converted ILMs and storage tanks to use FireSpitter texture switch - Less parts!
* Added RocketParts to the radial tank.
* Required Resources (Machinery, etc.) now scale efficiency, so a module half-full of Machinery can operate at 50% of it's usual capacity.
* PDU's now trickle charge (as can be seen by the flow) so they use less fuel when not at full capacity, extending their life.
* Moved over to the stock toolbar (deprecating Toolbar support).
* New MKS Mark III modules. These can be used for MKS or OKS. They are also a larger form factor.
* The following modules are now MKS-III's:
    * Fabrication Plant
    * Machinery Plant
    * Refinery
    * Repair Shop
* The following modules have both OKS and MKS-II form factors:
    * BioLab
    * Aeroponics
    * Kerbitat
    * Science Lab
    * C3

**NOTE:** Mark-III modules do not require a C3.

* The Outfitter drone has been deprecated. The model is now used for new iterations of the pioneer module better suited to the Mk-III modules.
* The Machinery Plant can now make RocketParts!
* New Module: Fuel Refinery. This module can create LFO and LH2/MonoPropellant from Water, and also has the same BioMass generator as the BioLab (for making Polymers in the field).
* Both SpareParts and Machinery are now used over time. Machinery's reduction will reduce module efficiency (SpareParts just cause operation to cease when they hit zero). As a result, time without a maintenance program have been doubled.
* The BioLab now requires the same efficiency part as the Aeroponics module.
* Efficiency is no longer based on Stupidity. Rather, it is based on the experience level and trait of the crew members. Engineers are best, Scientists are second best, Pilots are worst.
* Deprecated a bunch of unused textures/iconography in the interest of RAM overhead.
* Engineer Kerbals can perform EVA maintenance and automatically transfer in SpareParts from suitable sources (ILMs, storage containers, etc.).
* CTT Integration:
    * Scanners, radial tank, and pioneer kits moved to 'Resource Utilization'.
    * Nukes moved to 'Nuclear Power'.
    * Drills moved to 'Off-World Mining'.
    * All things OKS moved to 'Short Term Habitation'.
    * All things MKS-II plus all ILMs moved to 'Long Term Habitation'.
    * MKS-III Repair Facility moved to 'Self Sufficient Outposts'.
    * MKS-III Refinery and the new Fuel Refinery moved to 'Advanced Off-World Mining'.
    * MKS-III Fabricator and Machinery Plant moved to 'Orbital Assembly'.
    * Logistics Hub and the EL parts moved to 'Orbital Megastructures'.

**NOTE:** The EL orbital dock and Recycler are not in yet!

#### Version 0.21.3 - KSP Version: 0.25
* Updated KERT version.
* Updated CRP.
* Updated ORSX.
* Moved MKS/OKS below a Kolonization folder for better package management compatibility.
* Updated USI Tools.
* Added new maintenance drone for resupplying your modules.
* Buffed all modules to 5 SpareParts, 50 for those with efficiency parts, and 150 for the Repair Shop.
* Increased range of EVA repair modules.
* Updated the MKS planetary survey camera for SCANSat (It can find Water, Ore, Minerals, and Substrate).

#### Version 0.21.2 - KSP Version: 0.25
* Fixed bug with the OKS Science Lab.
* Converted MKS/OKS PDUs to nuclear reactors.
* New PDU models.
* Radial tank for nuclear fuels.
* Deprecated Air Filter, switched the O2/CO2 portion of the Greenhouse to an Air Circluator generator.
* USI/ORSX updates.
* Bundled KERT to aid in resource transfer.
* The science lab will be able to convert Uraninite into EnrichedUranium. So now a refueling option exists.
* LqdHelium is being removed from the reactors as a coolant since I gave them all pretty new models with built in radiators.
* The MEP-* resources and all storage bits are being removed.
* Machinery types are being collapsed into one type - Machinery.
* The three repair resources are being collapsed into one type - ReplacementParts.
* The six manufactured goods are being collapsed into three - two old and one new (StructuralParts, ElectronicParts, MechanicalParts).
* The combination of all three T1 resources can make ReplacementParts.
* The combination of all three T2 resources can make Machinery.
* Deprecate the Assembly Plant.
* Deprecate the MEP ILM/ISU.
* Deprecate the MEP tank.
* Deprecate the Factory.

**NOTE:** You will need a method of transporting EnrichedUranium for maintenance transfers. There are three ways of doing this. All utilize the Kerbal EVA Resource Transfer mod by Marce (bundled).

* Via a KAS container with EnrichedUranium (a bottle container is included), or a container from the USI Exploration Pack.
* Via a container attached to the Maintenance Pod from the USI Exploration Pack and moved within 2.5m of the part to refuel.
* Via a container attached to a Packrat Rover from the USI Exploration Pack and moved within 2.5m of the part to refuel.
* Also - You can refuel SRBs through manual maintenance using this same mechanic.

#### Version 0.21.1 - KSP Version: 0.24.2
* Added option for opaque glass on the ag module.
* ORSX/CRP version sync.
* Added identifying colored bands to the inflatable storage modules.
* New 2.5m tube.
* New inflatable workspace module.
* ATM fix for the toolbar icons (Thanks Taverius!).
* Added SolidFuel to the ILMs.

#### Version 0.21.0 - KSP Version: 0.24.2
* Added FireSpitter version file.
* Removed Karbonite as part of the bundle to ease download pressure.
* Removed ORS from the current bundle.
* Moved Karbonite-based drills to a legacy folder.
* Better DRE and ATM support (Thanks Taverius!).
* Target info for Orbital Logistics (Thanks Marce!).
* Update to the RemoteTech config to be more neighborly.
* NEW MODULE: Science Lab. Same functionality as stock science lab in MKS/OKS form factors, with a greater mass combined with a better transmission rate.
* Moved Survey Camera to science.
* Fixed missing Water from the ScanOMatic.
* Gave the ILM for refueling it's own decal.
* Adjusted LFO ratio in the refueling ILM, added monopropellant. These changes are generally not retroactive, be aware.
* Added a new OKS 0.25m hub (essentially a 1.25m with large docking rings added).
* OKS modules now have flags!
* New texture and a rotating ring for the HabRing.
* New texture for the ILM modules.
* New texture for the OKS ag module.
* The Pathfinder Module - An all-in-one module with just the right level of supplies and storage for a fledgling colony.
* Due to the instability with ORS, I have created a new project based off of ORS (ORSX) and migrated all of my resource mods to it. The ORS folder and DLLs are deprecated, and ORSX will not interfere (or be interfered with by) ORS. CRP will be ORSX based going forward as well.

#### Version 0.20.9 - KSP Version: 0.24.2
* Switched converters to support TAC-LS 0.10.
* Latest USI tools.
* Latest Module Manager.
* Latest FireSpitter.
* Latest CRP.
* Water for Kerbin and Tylo.
* Replaced Karbonite Antenna with a new scanning antenna for MKS resources (At this time the deploy is purely cosmetic).
* Added new MKS-style drills derived from the BahamutoD drill model, deprecated the Karbonite re-modeled ones.
* Corrected ILM to say Karbonite not Kethane.
* Corrected typo on Aeroponics Module.
* Moved ORS into the USI folder to resolve version conflict issues.
* Removed Karbonite_PartsPack from the release as these bits are now redundant. These will be deprecated after KSP 0.25, along with other legacy parts.

**NOTE:** This will be the last version with Karbonite bundled as all hard dependencies to it are being removed (We will of course share a common dependency on CRP and ORS).

#### Version 0.20.8 - KSP Version: 0.24.2
* Fixed a bug in the Module Base config.

#### Version 0.20.7 - KSP Version: 0.24.2
* 40A and 40B drills now have more clear labeling (Ore/Sub/H20/Min vs Karbonite).
* Fixed resource name issue with the detection array (Aquifer vs Water).
* Added Anchor Module to the Module Base - Dynamic mass/com adjustments - Less wiggling bases.
* Added RemoteTech2 support.
* Fixed issue where Logistics Hub could cause an overflow.
* Added the new Station Manager tool by Cyrik - All kinds of MKS status goodness.
* Added refueling ILM's for OKS/MKS that have LiquidFuel, Oxidizer, and Karbonite.

#### Version 0.20.6 - KSP Version: 0.24.2
* Logistics Hub fixes (thanks Cyrik!).
* Bundled CRP 0.1.0.
* Recompiled against ORS 0.1.2.
* More license stuff.

#### Version 0.20.5 - KSP Version: 0.24.2
* Tweaked Life Support contents in the radial tank.
* Refreshed ORS.dll.
* Updated to latest Karbonite version 0.3.2.
* Removed ORS folder from MKS as this is now part of CRP.
* Removed machinery input on the Machinery Plant to fix an issue where it was cannibalizing operational modules.
* Removed surface attachment from OKS Hub.

#### Version 0.20.4 - KSP Version: 0.24.2
* Removed ORS detection from stock antennas.
* More Logistics Hub improvements.
* Fixed issue with radial tanks where they were short several resources.
* Removed anything filled with hobos and bees from the VAB (Legacy parts).
* Fixed radial tank costs - No more free money!
* KSP-AVC Support included (Stable only - No Pre-Release).
* Reduced cost of OKS cap.
* Updated to latest CRP.

#### Version 0.20.3 - KSP Version: 0.24.2
**THIS WILL INCLUDE DEPRECATED MODULES! See Deprecation Instructions below.**

**DEPRECATED MODULES:**
* MKS_Harvester
* MKS_Terraformer
* OKS_Terraformer

**CHANGED MODULES:**
* MKS_Greenhouse
* OKS_Greenhouse

**Feature List:**
* Updated Active Texture Management and TextureReplacer support.
* Community Resource Pack Integration.
* Karbonite now bundled in the download.
* Removed BahamutoD drills (as these do not work with ORS).
* The Logistics Hub is now open for business again!
* Corrected Karbonite values for Minmus (CRP Fix).
* Added a new radial tank with more discreet resource selection.
* Updated FireSpitter and TweakScale versions.
* Governor toggle now persists.
* Deprecated the EnrichedSoil requirement and resource.
* Deprecated Terraformer (Purify has been moved to Greenhouse).
* Deprecated Harvester.
* Added an MM config to add Ore, Minerals, Aquifer, and Substrate extraction to the two Karbonite drills.
* The Karbonite Detection Array will now also scan for Ore, Substrate, Minerals, and Aquifer. This is bundled with Karbonite.
* Added CLS support to the OKS AgModule.
* Added new 'Deprecated' textures for deprecated modules and moved these to a LEGACY folder. Better to fill modules with space hobos and bees than to break bases.
* Implemented new USI_Converter module, so there is no longer a dependency on TAC-LS. TAC still works, but life support is not required.
* Monoprop can now be shipped via the logistics hub, which is now free of bees.
* Added Toolbar support for Colony Logistics.
* Updated Active Texture Management and TextureReplacer support.
* Community Resource Pack Integration.
* Karbonite now bundled in the download.
* Removed BahamutoD drills (as these do not work with ORS).
* The Logistics Hub is now open for business again!
* Corrected Karbonite values for Minmus (CRP Fix).
* Added a new radial tank with more discreet resource selection.
* Updated FireSpitter and TweakScale versions.
* Governor toggle now persists.
* Deprecated the EnrichedSoil requirement and resource.
* Deprecated Terraformer (Purify has been moved to Greenhouse).
* Deprecated Harvester.
* Added an MM config to add Ore, Minerals, Aquifer, and Substrate extraction to the two Karbonite drills.
* The Karbonite Detection Array will now also scan for Ore, Substrate, Minerals, and Aquifer. This is bundled with Karbonite.
* Added CLS support to the OKS AgModule.
* Added new 'Deprecated' textures for deprecated modules and moved these to a LEGACY folder. Better to fill modules with space hobos and bees than to break bases.
* Implemented new USI_Converter module, so there is no longer a dependency on TAC-LS. TAC still works, but life support is not required.
* Monoprop can now be shipped via the logistics hub, which is now free of bees.
* Added Toolbar support for Colony Logistics.

**Deprecation Instructions:**
Deprecated modules have been moved to a LEGACY folder, and will be replaced with subdued textures and have all functions removed. this will prevent saves from breaking, and new users can easily delete the LEGACY folder. This folder will be reset with KSP 0.25.

#### Pre-Release 0.20.1 - KSP Version: 0.24.2 (Pre-Release)
* Updated to the new Karbonite Pre-Release (0.3.0).
* Added Karbonite PartPack (new drills).
* Removed TweakScale as an included library (less breaky stuff).

#### Pre-Release 0.20.0 - KSP Version: 0.24.2
* Updated Active Texture Management and TextureReplacer support.
* Community Resource Pack Integration.
* Karbonite now bundled in the download.
* Removed BahamutoD drills (as these do not work with ORS).
* The Logistics Hub is now open for business again!
* Corrected Karbonite values for Minmus (CRP Fix).
* Added a new radial tank with more discreet resource selection.
* Updated FireSpitter and TweakScale versions.
* Governor toggle now persists.
* Deprecated the EnrichedSoil requirement and resource.
* Deprecated Terraformer (Purify has been moved to Greenhouse).
* Deprecated Harvester.
* Added an MM config to add Ore, Minerals, Aquifer, and Substrate extraction to the two Karbonite drills.
* The Karbonite Detection Array will now also scan for Ore, Substrate, Minerals, and Aquifer. This is bundled with Karbonite.
* Added CLS support to the OKS AgModule.
* Added new 'Deprecated' textures for deprecated modules and moved these to a LEGACY folder. Better to fill modules with space hobos and bees than to break bases.
* Implemented new USI_Converter module, so there is no longer a dependency on TAC-LS. TAC still works, but life support is not required.
* Monoprop can now be shipped via the logistics hub, which is now free of bees.
* Added Toolbar support for Colony Logistics.

#### Version 0.19.5 - KSP Version: 0.24.2
* Fixed an issue with Required Resources spamming the log.
* Fixed EfficiencyParts to... you know... actually work.

#### Version 0.19.4 - KSP Version: 0.24.2
* New Module Manager version.
* CLS Compatibility for the FlexOTube and Workspace.
* Migration to KSP-I Experimentals ORS.dll pending 24.2 fix from Fractal.
* Pricing fix for the Equipment rigid storage tank.
* Reduced required equipment by 66% (MEP by 75%) to help with costing, launching, and mass.

#### Version 0.19.3 - KSP Version: 0.24.2
* Fixed conversion rates (oops!).
* Slightly increased consumables rates.
* New TweakScale bundled.
* New TextureReplacer config (hope this one works).
* Merged in WaveFunction's KSPI-Experimentals version of ORS for a 24.2 bugfix.

#### Version 0.19.2 - KSP Version: 0.24.2
* Updated costs.
* Updated conversion rates to mitigate any issues with floating point math.

#### Version 0.19.1 - KSP Version: 0.24.2
* Fixed issue with ILM animation.
* Added Karbonite TextureReplacer config.

#### Version 0.19.0 - KSP Version: 0.24.2
* Deprecation of Kethane.
* Karbonite integration.
* Model collider fixes.
* Config fixes/updates.
* Cost updates.
* New FireSpitter/TweakScale versions.
* ORS Patch (THIS IS A USI VERSION - SEE MY FORK FOR SOURCE).
* Fix for TextureReplacer (for reals this time... I think).

#### Version 0.18.8 - KSP Version: 0.24
* OKS - Orbital Kolonization!
* New FireSpitter/TweakScale versions.
* Fixed nagging issue with TextureReplacer.

#### Version 0.18.7 - KSP Version: 0.24
* Relocated files for ORS in an attempt to make Texture Replacer happy.

#### Version 0.18.6 - KSP Version: 0.24
* Fixed missing Storage Tank decals.
* Updated Module Manager.dll.
* Updated FireSpitter.dll.
* Updated TweakScale.
* Separated USITools from KoonyTools.

#### 0.18.5 - KSP Version 0.24
* Updated the FireSpitter.dll.

#### 0.18.4 - KSP Version 0.24
* Fixed broken 4/8m ExpandoTubes.
* Added a battery to the Module Base.
* Increased KAS container range of Module Base.

#### 0.18.3 - KSP Version 0.23.5
* Updated SCANsat configs.
* Added a Texture Replacer config to fix an issue with zero resources.
* Switched alternate animations to FireSpitter.

#### 0.18.2 - KSP Version 0.23.5
* Fixed config typo for recyclables.

#### 0.18.1 - KSP Version 0.23.5
* Re-uploaded the new version.

#### 0.18.0 - KSP Version: 0.23.5
**General Changes**
* New 'Tier' system to slowly graduate to self-sufficiency. All MKS modules moved to 'Utility', and spread across four techs:

**TIER 1 [Advanced Construction]**
* Colony Control Center [FORMERLY COLONY HUB]
* Harvester [NEW]
* Logistics Hub [MODEL CHANGED]
* Logistics Module [NEW - INFLATABLE]
* Machinery Plant [NEW]
* Mobile Repair Shop [NEW]
* Module Base [NEW]
* PDU
* Storage Tank [MERGED]
* Workspace Module [MODEL CHANGED]

**TIER 2 [Specialized Construction]**
* Aeroponics Module [FORMERLY GREENHOUSE]
* Agriculture Module [NEW - INFLATABLE]
* BioLab
* Habitation Module [NEW - INFLATABLE]
* Kerbitat
* Mobile Refinery [MERGED]
* Terraformer

**TIER 3 [Advanced MetalWorks]**
* Fabrication Module [MERGED]

**TIER 4/5 [Composites]**
* Assembly Plant
* Modular Factory [MERGED]

**Deprecated Modules**
* All refineries, fabricators, and factories have been consolidated into a single part per tier.
* The Water Generation Plant has been merged with the Terraformer.
* Recycler has been merged into the new Repair Shop.
* The large red/white storage tubs have been deprecated, and are replaced by Inflatable Logistics Modules.
* The rover tank is deprecated and will be replaced by radial tanks.
* The Colony Antenna is deprecated, and stock dish antennas used instead (via a new MM config).
* The old Colony Hub has been replaced with a new Colony Command Center (C3).

**Resources**
* ConstructionParts and ColonySupplies have been deprecated.

**Construction Parts have been replaced by Machinery:**
* Basic Machinery - Used by Tiers 1-3, crafted in Tier 2.
* Advanced Machinery - Used by Tiers 3-4, crafted in Tier 3.
* Specialized Machinery - Used by Tiers 4-5, crafted in Tier 4.
* MEP (Modular Equipment Packages - Six types) - Used by Tiers 1-5, crafted in Tier 5.

**ColonySupplies have been replaced by repair consumables:**
* Patch Kits - Used by Tiers 1-2, crafted in Tier 2.
* Repair Kits - Used by Tiers 2-3, crafted in Tier 3.
* Replacement Parts - Used by Tiers 3-5, crafted in Tier 4.

**Structural Parts**
* The two ball-style hubs are deprecated. These have been replaced with a Module Base (see below).
* New Module Base part that integrates a hub along with landing gear, designed to snap in place below all MKS modules. Includes glow in the dark stickers and a hefty KAS container capacity.
* The ExpandoTube has been renamed to the ExpandoTube4 for consistency with the 2 and 8.
* The Radial Port is deprecated, as everything is pretty much surface attachable (and the fixed tube will also be configured to surface attach properly).
* The Kolony Tube has been deprecated and is replaced with a RigidTube.

**Efficiency**
* Concept of 'Workspaces' vs. just using Crew Capacity (though you still get a bonus for crew cap).
* Concept of 'Living Spaces' that affects crew happiness, which in turn affects productivity.

**Other Changes**
* Tech tree integration - In addition to moving stuff to the right tier, categories have also been updated.
* Storage modules will see a 66% reduction in storage space because sometimes I suck at math, and miscalculated volume on a lot of the units.
* The Greenhouse has been broken into two parts - An Aeroponics Module (the current model, and what things will transform into) and a separate, Inflatable Agriculture Module with new efficiency mechanics based on having lots of crop space vs. 'growing stuff faster' in the same cooped-up module.
* Overhaul of RMB info with required supplies, timeframes in Kerbin days, etc.
* Proxy Logistics is now fixed to a 2KM range.
* Massive increase in resource and manufacturing rates (other than LS). Resources went up 100x, manufacturing about 30x.
* New concept - Efficiency Parts. Cases (like the Greenhouse) where you need more space, not faster construction (you can't make food grow faster). Flat ground increases efficiency (100%) per module, minimum 1. Applies to Kerbitat’s and Aeroponics Modules (formerly Greenhouse).
* Inertial dampeners that can be engaged on the new Module Base - Prevents bases from wiggling/jumping.
* Integration with Connected Living Spaces.
* All MKS modules can now also work as Extraplanetary Launchpad’s Workshops.
* A climbable cargo net!
* Separated lights and floodlights for better lag and light management.
* TAC-LS 0.9 integration.
* The C3 does **NOT** have built in proxy logistics for PunchCards - You will need to use one of the stock dish antennas.
* ScoopOMatic is now a surface only (no map view) device more for field science. The stock dish antennas have been turned into SCANsat compatible scanners for finding ORS resources.
* Resources have been consolidated into six categories with matching ILM's and tweakable inline tanks.

#### Version 0.17.0 - KSP Version: 0.23.5
* ORS Support (Experimental).
* Orbital Logistics (Experimental).

#### Version 0.16.7a - KSP Version: 0.23.5
* Hotfix for lights issue.

#### Version 0.16.7 - KSP Version: 0.23.5
* New models with integrated lights, thinner cage bars, and updated textures (still WIP).
* Identifying markers on all MKS modules (Currently just a number, will add iconography in a future release).
* Two new ExpandoTube sizes - XL and Mini.
* Tube-style KAS pipe (FlexOTube).
* Fixed bug where the generator either showed no space, or drained batteries.

#### Version 0.16.6 - KSP Version: 0.23.5
* Hotfix for issue where ORS lags out when entering the Mun SOI.

#### Version 0.16.5 - KSP Version: 0.23.5
* Fixed Recyclables (again).
* Experimental ORS support - Not official, but assets are there along with Kerbin/Mun for testing.
* ScanOMatic to support ORS (+ science).
* Tweaks to the ExpandoTube - Better KAS support, less random grappling and explosions when compressed.

#### Version 0.16.4 - KSP Version: 0.23.5
* Fixed typos, made prettier module info.
* New KAS-able, radially attached, inflatable docking tube.

#### Version 0.16.3 - KSP Version: 0.23.5
* Fixed issue with Docking Port.

#### Version 0.16.2 - KSP Version: 0.23.5
* Fixed issue with Workspace model.

#### Version 0.16.1 - KSP Version: 0.23.5
* Added CoolBeer configs to download.
* Changed Recycleables to Recyclables.

#### Version 0.16.0 - KSP Version: 0.23.5
* Initial Release!

#### Version 0.15.0 - KSP Version: 0.23.5
* Folder reorganization to support better asset reuse.
* Rebalancing of power consumption.
* New emissives for all modules with windows.
* New Workspace module (a nice cap to hub/tube junctions, also helps efficiency).
* Increased crew capacity in modules.
* New cageless hub (more aesthetic).
* Minor texture/model tweaks.

#### Version 0.14.2 - KSP Version: 0.23.5
* Proximity Logistics is now limited to Storage parts, as well as a rotating antenna for transferring in PunchCards.
* New PDU unit (about 20 times the weight and power as an RTG).
* Changed efficiency range from 10-200 to 25-250.
* Adjusted build times of ConstructionParts.
* Code optimizations and fewer crashes.

#### Version 0.14.1 - KSP Version: 0.23.5
* Fixed a collider and hatch issue with all refinery models.
* Complete revamp of Proximity Logistics - Now requires proximity to a Storage Hut (pancake style) or Colony Hub to operate, and is more expansive in what it will transfer. Requires CFG mod to work, but will not break saves.
* Made efficiency output a bit less verbose (one line, not two now).
* Added new MKS-styled parts for four-way hubs, tubes, and a custom docking port.

#### Version 0.14.0 - KSP Version: 0.23.5
* New models based off of the NASA Mars DRM concept art. This will be the look and feel for go-live.
* Efficiency - Crew members, available working space, and even factors like crew's location in the colony and their stupidity score; all affects module efficiency.
* Water Generation Module (Liquid Fuel + Oxidizer -> Water; Kethane + Oxygen -> Water).
* Proximity Logistics - Tired of Krakens eating your base, or pretending Kerbals can walk through a 6" pipe? Proximity Logistics lets MKS modules store or retrieve resources they need for operation from other landed ships within a set radius. KAS and docking ports are still supported as well.

#### Version 0.13.1 - KSP Version: 0.23.5
* RemoteTech integration with Colony Hub.
* New storage models (three types).
* Brought back legacy Storage Hut.

#### Version 0.13.0 - KSP Version: 0.23.5
* Review of all resource masses and storage capacities.
* Added 'RapidConstruct' for the Construction Hub (same as old spec.). New default without ConstructionParts is much slower, but let's you bootstrap easier.
* Divided the Storage Hut into 3 separate Storage Hut's.
* Updated models for the Control cap, and a new Kerbitat cap.
* New rover-friendly storage models (two types).
* Removed ConstructionParts requirement for Colony Hub and Construction Hub.
* Reduces supply requirement for the generators.

#### Version 0.12.0 - KSP Version: 0.23
* Fixed issue where some of the configs for Secondary and Tertiary manufacturing were not working.
* Added new resources: PlasticParts, ElectronicParts, MechanicalParts, and Recycleables.

#### Version 0.11.0 - KSP Version: 0.23
* Replaced all working models with new models (these should remain pretty static).
* Implemented inter-part dependencies (modules need caps).
* Finished up resource lists and all supply chain modules (module list should also remain pretty static).
* New Recycler module.