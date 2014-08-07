#### Version 0.19.5 - KSP Version: 0.24.2
* Fixed an issue with Required Resources spamming the log.
* Fixed EfficiencyParts to... you know... actually work.

#### Version 0.19.4 - KSP Version: 0.24.2
* New Module Manager version.
* CLS Compatibility for the FlexOTube and Workspace.
* Migration to KSP-I Experimentals ORS DLL pending 24.2 fix from Fractal.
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
* ORS Patch (THIS IS A USI VERSION - SEE ROVERDUDE'S FORK FOR SOURCE).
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