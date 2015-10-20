[The official Changelog is located in the github repository](https://github.com/BobPalmer/MKS/blob/master/FOR_RELEASE/GameData/UmbraSpaceIndustries/Kolonization/CHANGELOG.txt).

#### Version 0.31.11.2 - KSP Version: 1.0.4
* Fixed KIS config of the anchor hub.

#### Version 0.31.11.1 - KSP Version: 1.0.4
* Quick patch to fix the attachment nodes on the anchor hub.

#### Version 0.31.11 - KSP Version: 1.0.4
**From Mhoram:**
* Fixed several typos.
* Made fertilizer available in the OKS ILMs.
* Take TAC-LS resource consumption into account when displaying base stats.

#### Version 0.31.10 - KSP Version: 1.0.4
* All Kontainers and mini-ILMs are now EVA repaintable.
* Added numeric decals to the mini ILM to aid in repainting.
* Added a handy KIS 'saddle bag' to Kontainers, holds 500L.
* Converted Kontainer images to DDS.
* Added alternate nodes to the rigid tube to better connect with ball hubs, etc.
* Added a new anchor hub - this small hub is KIS storable, can be anchored to the ground, and works very well if you want to make a base with 100% KIS components (this would be your root part).
* Adjusted the regolith sifter - the resource threshold has been removed at the expense of efficiency, making this a much more viable first harvesting part.
* Adjusted several colliders to add a bit more leeway for ground contact.
* Added 6-way station hub (thanks Enceos!).

#### Version 0.31.9 - KSP Version: 1.0.4
* Adjusted Duna Module collider to allow for easier selection of crew hatch.
* Correctly moved the OKS PDU to Legacy.
* Lowered mass and cost of the Mk-V ILM.
* Corrected missing decals on the Duna base module.

**NOTE:** See changelog for 0.31.7 and 0.31.8 for other changes, as those were pre-releases and this changelog only includes new fixes added before moving to a full release version.

#### Version 0.31.8 - KSP Version: 1.0.4
More community fixes!

**Fom Gnurfos:**
* Allow EPL workshops to drain RocketParts through logistics.
* Minor fix to the description of MK3 refinery.

**From mhoram:**
* Fix small issues with rover logistics.
* Add ModuleFieldRepair to nukes to enable Maintenance.

**And other fixes!**
* Corrected hatches and colliders on MKS Module.
* Fixed ModuleBase feet.
* Fixed missing light animations for inflatable parts.
* Added light emmissive to docking port.
* Changed demo blick's con text menus to avoid confusion.
* Added box collider to the bubble hub.
* Reduced drill mass to be inline with stock.
* The Akademy is now a lot heavier - 6.5 tons - since most modules get their weight from added machinery.
* Separated senders and receivers for power generation. A PowerDistributor can distribute power via a PowerCoupler. Both have separate ranges and can be on the same part.
* The Power pack is a short range PowerDistributor and PowerCoupler. So it can power up devices within 500m.
* The (new) PDU also has both PowerDistributor and PowerCoupler capabilities, but has a very long distribution range (15km). PDUs should be the 'Hub' in a hub and spoke base design. It als takes on the centrifuge and breeder functions of the fuel refinery.
* THE MKS AND OKS PDU MODULES SHOULD BE CONSIDERED LEGACY AND WILL BE DEPRECATED WITH KSP 1.1!
* Separated logistics from MKS efficiency, so you can now easily have parts that are not MKS modules subscribe to rover logistics and power distribution. This module is added to all MKS modules and stock drills.

#### Version 0.31.7 - KSP Version: 1.0.4
First off - a ton of community fixes in this one. Thanks so much for helping out!

**Fixes and updates from mhoran:**
* Updated the OctoLander's Connected Living Space config.
* Created Connected Living Space configs for the Mk-V modules.
* Removed references to no longer existing parts.
* Fixed an issue with the OctoLander CoM offset.
* Correct inconsistent FSFuelSwitch mass definitions.
* Updates to the Resource Overview.
* Adjust Recyclables DumpExcess behaviour for TAC-LS.
* Remove Rover Logistics Resource Oscillation.

**Fixes and Updates from geoffromer:**
* Fixed NaN bugs in Orbital Logistics.
* Added transfer time display to the new transfer window.
* Fix typos in logic for determining source and destination situations.
* Fixed radian conversion bug in Orbital Logistics.

**Fixes from fmatosqg:**
* Fix TAC-LS file for MKV: needed machinery must match available space.

**Fixes from Kerbas-ad-astra:**
* Corrected bunlkeadProfiles.

**I did a few things too :)**
* Updated USI Tools version.
* Added a new 'demolition pack' part, that allows you to destroy whole vessels, sub-trees of parts, or arbitrarily destroy any part. KIS compatible.
* Added a new set of nuclear reactors in 0.625/1.25/2.5/3.75 form factors. HELP WANTED: I would love to see a pull request with an MM config for NFE!
* Added alternate configs for OSE Workshop that utilizes MKS style chains, and adds workshop capabilities to both the Mk-V and Mk-III workshops.
* The Logistics Rover now has emissive effects.
* The original Mk-II Aeroponics, Kerbitat, and Pioneer modules have been replaced by the slick new 'Duna' series modules (I'll be deprecating the Mk-x designations over time because they are a bit confusing). This newer module is meant to stack in-line with the Karibou, or be used without a module base. The radial nodes are dual-sized, one for connecting to other parts, and an inset node for accepting Mk-V modules. The Duna series modules can be put in a 3.75m fairing either horizontally or vertically! This module also has dual flag transforms, and the floodlights (four light sources) have been replaced with a single light source to help reduce lag.
* The Bahamuto style drills have been replaced with reskinned stock drills. NOTE!!! THIS WILL CAUSE SHIPS WITH THE OLD DRILLS TO LEAP INTO THE AIR!!! DETACH OLD DRILLS OR HILARITY MAY ENSUE!
* All of the MK-V inflatables now light up!
* Modified the Module and Mobile base parts to be compatible with the Duna series modules.

#### Version 0.31.6 - KSP Version: 1.0.4
* Updated to CRP 0.4.4.
* Made the MDS visible... again.
* Adjusted module order on the Akademy (should fix some right click menu issues).
* All MK-III's have internal access to KIS storage.
* Drills moved under USI Kolonization Division so they should show up properly now.
* Fixed round tank names.
* Fixed fuel quantity in the 5m tank.

#### Version 0.31.5 - KSP Version: 1.0.4
* Converted Kontainers to use scale vs rescaleFactor.
* Added 5m Kontainers.
* Added KIS Kontainers.
* Reintroduced the MDS with a pair of attachment nodes.
* Fixed issue where orbital stations needed to be 'landed'.
* Added seven sizes of round tanks.
* Added internal KIS access to Mk-II base modules.
* Moved all MKS and Kontainer parts out of Utility as they now have custom tabs.
* Added control capability to all MK-III modules.
* Added KIS storage to the Koala lander.
* Added biome scanner capability to the ScanOMatic.

#### Version 0.31.4 - KSP Version: 1.0.4
* Reduced the insane SAS of the Logistics Rover (no more sick flips).
* Fixed issue with base mass of the supply pack.
* AntennaRange compatibility for the Comm Lab.
* Various bulkhead profile and temperature fixes.
* MKS/OKS Workspaces and the Mk-V Workshop now have EL Productivity of 2.
* Fixed an NRE bug with the Akademy.

#### Version 0.31.3 - KSP Version: 1.0.4
* For orbital bases, the OKS Workspace counts as an efficiency part for the MK-III Refinery and Fabricator.
* Automated Life Support distribution now includes Food, Water, and Oxygen for TAC-LS compatibility.
* The Akademy now includes a high-capacity research center. Same stats as the MPL but three times the data and science storage, and requires two crew to operate.
* MKS Aeroponics had cultivator efficiency reduced to only slightly better than OKS cultivation.
* Fixed TAC-LS Kerbitat food conversion rate.
* Updated descriptions to include new efficiency parts.
* Fixed negative costs with 3.75m Kontainers.
* Corrected some of the TAC-LS converters.
* Logistics Rovers must be under 3 tons in order to be operational.

#### Version 0.31.2 - KSP Version: 1.0.2
* Updated CTT to reflect new modules.
* Created custom categories for Colonization and Freight.
* Lowered Power Pak fuel usage and fuel capacity by 90%.
* Fixed TAC-LS configs... again.
* Defaulted tech node for all Mk-V stuff to Advanced Construction if you're just using the stock tech tree (boo! use CTT!).
* Reduced capacity of Supply Pak by 50% (no bags of holding!).
* Tweaked down Ore storage capacities (5L vs 1L).
* Bumped up the cost of the radial Mk-V modules.
* CommPak now has RT support.
* Added liquid tanks in a Mk-V form factor.
* Fixed collision issue with inflating Hab Module.
* Corrected invalid animation in AuxCon.
* Fixed typo preventing Fertilizer from showing up in the supply packs.
* Fixed incorrect Workshop converter ratios.

#### Version 0.31.1 - KSP Version: 1.0.2
* Removed LEGACY folders since it turns out 0.31.x is save breaking.
* Added colored markers to the Hab and Workshop inflatables to aid in identification while deflated.
* Tweaked the Agroponics converter values.
* Fixed texture issue with reactors.
* Updated TAC-LS configs.
* Added KAS storage to the 'Koala' lander.

#### Version 0.31.0 - KSP Version: 1.0.2
* Fixed most of the log spam with the colony overview window. 
* ScanOMatic Soil Sampler shows surface concentrations of all MKS resources.
* Rebalanced the Greenhouse module:
    * A USI-LS Greenhouse or Pioneer Module operates at 50% efficiency.
    * A Mk-V Ag Module operates at 75% efficiency.
    * An Aeroponics Module operates at 90% efficiency.
* Mk-V Ag Modules and the Aeroponics Module have a new converter called 'Agroponics'. This adds Fertilizer as an input (25% of the Mulch amount) but in return grants a lossless conversion.
* Added Fertilizer to various containers.
* Added Mulch storage to the Pioneer Modules.
* Added MonoProp and LiquidFuel storage tanks.
* Fixed mass issue with Water conversion.
* Fixed various cost issues.
* Temporarily removed the MDS part as it needs a rework.
* The HabDome, Agriculture Module, and Radial Tank have been deprecated to 'LEGACY'. The Hab and Ag Modules are replaced by Mk-V equivalents, and the Radial Tank is replaced by Kontainers.
* The Fuel refinery now requires a Mk-V Mini-Lab as an efficiency part.
* The Fabricator now requires a Mk-V Workshop as an efficiency part.
* The Refinery now requires a Mk-V Sifter or Smelter as an efficiency part (either work).
* Mobile and Module Bases now have attachment nodes.
* Efficiency Parts can now span disconnected ships.
* PDUs, when crewed by an engineer, can transmit power.
* Scrap Parts can now either be scrapped into Recyclables or cannibalized for SpecializedParts.
* Removed Anchor/Dampener functionality as it is no longer needed with the disconnected base logistics.
* Added Fertilizer and Mulch to the OKS Ag Module.
* Added EL Workspace and KerbalStats configs.
* Added Filter Extension support for the octagonal profile.
* Added placeholder IVA for Akademy.
* Added storage for Machinery, Recyclables, SpecializedParts and Fertilizer to Kontainers.
* Changed tank texture/model.

**New parts:**
* Mini Rover - when crewed by a pilot enables disconnected resource transfers.
* Ag Module (replaces the old Ag Module) - can independently create Organics.
* Airlock - serves as a vessel entry point.
* Auxiliary Control - adds a radial command pod.
* BallHub - structural connector.
* Mini-Lab/Comms - Small low efficiency Science Lab and antenna.
* Hab Module (replaces the old HabDome) - can convert organics to Supplies.
* Mini-ILM (small radial ILM).
* 'Koala' Lander (lighter than the module base, four Mk-V attachment points).
* Mount-Point - Battery and surface attachment point.
* 'Scout' pod - 2-man pod with built in avionics.
* Power Pak - Depletable RTG and power distribution module.
* Regolith Sifter - allows for basic resource harvesting, also an efficiency part.
* SmeltOMatic - converts resources to raw materials, also an efficiency part.
* Supply-Pak - Radial storage container.
* Workshop - Allows basic fabrication, also an efficiency part.

**Advanced Logistics:**
* A PDU with an engineer can now transfer EC for the use of converters to disconnected ships within 2KM.
* If a converter module is within 150m of an MKS workspace module with a pilot, converter inputs will be retrieved from disconnected ships up to 750km away.
* When using the context menu to perform maintenance, ships within 500m will be considered when looking for resources to store or retrieve.

#### Version 0.30.4 - KSP Version: 1.0.2
* Rolled back a change that was causing massive log spam.
* Fixed Kontainer masses.
* Changed flow mode for the converters on the Refinery.

#### Version 0.30.3 - KSP Version: 1.0.2
* Added Changelog file.
* Fixed some log spam.
* Bundled new Kontainers/Tanks.
* Removed surface attach from Oct-3.75 adapter.
* Fixed various cost issues.
* Fixed missing textures for OKS ILM.
* Fuel refinery now has Uraninite and DepletedUranium conversion capabilities.

#### Version 0.30.2 - KSP Version: 1.0.2
* Updated KIS support (thanks Goldenpsp).
* Removed redundant SCANsat config.

#### Version 0.30.1 - KSP Version: 1.0.2
* Remove EL overrides.
* Fixed output of Pioneer Modules for TAC-LS.
* Adjusted RocketParts quantity in various modules.
* Added CLS to Orb Dock.
* Adjusted RocketParts amount.
* Allow orbital scrapping.
* CRP/Version Update.
* Tech Tree/CTT Update.
* Converted all images to DDS.
* Fixed cost issue with some MK-III modules.
* Module/Mobile bases can now receive scrapped parts.

#### Version 0.30.0 - KSP Version: 1.0
* KSP 1.0 compatibility!
* PunchCards have been deprecated.
* SpareParts have been deprecated.
* TAC-LS is no longer the default life support system - USI-LS is now considered default/recommended.
* All resources are now in 1L units.
* The Science Module has been deprecated and its functionality moved to the Pioneer Module.
* The BioLab module has been deprecated as its functionality is no longer needed.
* All MKS/OKS modules come with a token amount of Machinery by default.
* The C3 has been replaced by the Pioneer Module. This is a Mk-II/OKS Module that combines a Science Lab along with a 25% efficiency Greenhouse.

**NOTE:** These should NOT be turned on if you are using a higher efficiency Greenhouse part!

* The Kerbitat now has a single generator - Kerbitat - that converts Organics to Supplies.
* The Aeroponics Module has two generators: a 75% efficiency Greenhouse, and a new module, the Cultivator. This is only available on the MKS (ground) version, and can convert Water and Substrate into Organics. The best bit is that you can now create surplus Supplies easily.
* A new 3.75-Octo service module with integrated storage, RCS, and landing gear to go with the Mk-III modules.

#### Version 0.22.9 - KSP Version: 0.90
* Extreme weight loss edition. Shaves 5MB of texture memory.

#### Version 0.22.8 - KSP Version: 0.90
* Tank quantity / mass / warehouse fixes.
* Newest patched FireSpitter.
* Updated Regolith.
* Fixed bug with efficiency - before, 100% of efficiency was based on ship Kerbals not module Kerbals. This has been changed to be 100% from module Kerbals with a 10% bonus for ship Kerbals.
* PDU's can now be maintained.
* Corrected bug with OKS Aeroponics rate.
* PDUs now produce XenonGas as a waste product.
* PDUs now properly push DepletedUranium to Science Labs.
* OKS Caps now contain an option for RCS storage.
* Kerbals are no longer trapped in the Workspace Module.
* Added MobileBase - ModuleBase with no landing struts, and wheel mounting plates.
* Added KAS storage to Mk-III modules.
* Module Base and Mobile Base now work as part warehouses.
* Adjusted amount of DepletedUranium waste from PDUs.
* Added ability for engineers to scrap parts via right click and turn them into recyclables.
* Recyclables from scrapping will go into nearby (within 2KM) radial tanks, ILMs, and storage tanks.
* Updated Akademy to properly reward stars (and not too many).

#### Version 0.22.6 - KSP Version: 0.90
* Updated Regolith, Module Manager, and SCANSat config.

#### Version 0.22.5 - KSP Version: 0.90
* Updated Regolith.
* Fixed issue with generators not showing up.
* Akademy can now train Kerbals.
* Removed duplicate asset.
* ScanOMatic is now KAS attachable.
* Typos.

#### Version 0.22.4 - KSP Version: 0.90
* Fixed collider issue with the Mark-III modules.
* Some nice extended fuel payment logic from Marce for the logistics hub.
* Fixed bugs in EVA Maintenance.
* Some radial and storage tank cost tweaks from Ramarren.
* Added a new module - Training Akademy - allows Kerbals to train other Kerbals.
* Various generator tweaks.
* Deprecated science definitions, ScanOMatic now used to unlock biomes for resource data.
* Included patched Firespitter and updated other dependencies.

#### Version 0.22.3 - KSP Version: 0.90
* Fixed issue with EVA Kerbals.

#### Version 0.22.2 - KSP Version: 0.90
* Updated FireSpitter.
* Updated Regolith.
* Updated CRP.
* Added new orbital launchpad part for EL adaption.
* Added a crew hatch, lights, and ladders to the MK-III MKS module.
* MKS-II C3 is now also an EL survey station.
* The refinery will dump excess Metal, Chemicals, Rare Metals, and Exotic Minerals. This way you are not stuck with resources you are not using (either for construction or for profit).
* Updated costs for Pioneer Packs, Science Labs, and inflatable storage.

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

**NOTE:** That if you have ILMs that clip, you will want to correct this before installing this update!

* Added Uraninite to the Ore/Substrate drill.
* Added Uraninite as an option for the radial supply tank.
* Removed need for SpareParts from repair shop.
* Swapped recipe for SpareParts to be metal/polymers/chemicals.
* Added LiquidHydrogen to the refinery ILM.
* Added automatic SpareParts distribution to the Repair Shop (if fully manned).
* Added automatic EnrichedUranium distribution to Science Lab (if fully manned).
* New model for manufacturing modules (MKS Mark III).
* Octagonal to 3.75m adapter.
* EL integration!
* Removed all old LEGACY parts - we need the space for more mods...
* Converted ILMs and storage tanks to use FireSpitter texture switch - Less parts!
* Added RocketParts to the radial tank.
* Required Resources (Machinery, etc.) now scale efficiency, so a module half-full of Machinery can operate at 50% of its usual capacity.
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
* Deprecated Air Filter, switched the O2/CO2 portion of the Greenhouse to an Air Circulator generator.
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
* Added option for opaque glass on the Ag module.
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
* Gave the ILM for refueling its own decal.
* Adjusted LFO ratio in the refueling ILM, added MonoPropellant. These changes are generally not retroactive, be aware.
* Added a new OKS 0.25m hub (essentially a 1.25m with large docking rings added).
* OKS modules now have flags!
* New texture and a rotating ring for the HabRing.
* New texture for the ILM modules.
* New texture for the OKS Ag module.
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
* 40A and 40B drills now have more clear labelling (Ore/Sub/H20/Min vs Karbonite).
* Fixed resource name issue with the detection array (Aquifer vs Water).
* Added Anchor Module to the Module Base - Dynamic mass/CoM adjustments - Less wiggling bases.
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
* Added CLS support to the OKS Ag Module.
* Added new 'Deprecated' textures for deprecated modules and moved these to a LEGACY folder. Better to fill modules with space hobos and bees than to break bases.
* Implemented new USI_Converter module, so there is no longer a dependency on TAC-LS. TAC still works, but life support is not required.
* MonoProp can now be shipped via the logistics hub, which is now free of bees.
* Added Toolbar support for Colony Logistics.

**Deprecation Instructions:**
Deprecated modules have been moved to a LEGACY folder, and will be replaced with subdued textures and have all functions removed. This will prevent saves from breaking, and new users can easily delete the LEGACY folder. This folder will be reset with KSP 0.25.

#### Version 0.20.1 - KSP Version: 0.24.2
* Updated to the new Karbonite Pre-Release (0.3.0).
* Added Karbonite PartPack (new drills).
* Removed TweakScale as an included library (less breaky stuff).

#### Version 0.20.0 - KSP Version: 0.24.2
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
* Added CLS support to the OKS Ag Module.
* Added new 'Deprecated' textures for deprecated modules and moved these to a LEGACY folder. Better to fill modules with space hobos and bees than to break bases.
* Implemented new USI_Converter module, so there is no longer a dependency on TAC-LS. TAC still works, but life support is not required.
* MonoProp can now be shipped via the logistics hub, which is now free of bees.
* Added Toolbar support for Colony Logistics.

#### Version 0.19.5 - KSP Version: 0.24.2
* Fixed an issue with Required Resources spamming the log.
* Fixed EfficiencyParts to... you know... actually work.

#### Version 0.19.4 - KSP Version: 0.24.2
* New Module Manager version.
* CLS Compatibility for the FlexOTube and Workspace.
* Migration to KSP-I Experimental ORS.dll pending 24.2 fix from Fractal.
* Pricing fix for the Equipment rigid storage tank.
* Reduced required equipment by 66% (MEP by 75%) to help with costing, launching, and mass.

#### Version 0.19.3 - KSP Version: 0.24.2
* Fixed conversion rates (oops!).
* Slightly increased consumables rates.
* New TweakScale bundled.
* New TextureReplacer config (hope this one works).
* Merged in WaveFunction's KSPI-Experimental version of ORS for a 24.2 bugfix.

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
* Separated USITools from KolonyTools.

#### Version 0.18.5 - KSP Version 0.24
* Updated the FireSpitter.dll.

#### Version 0.18.4 - KSP Version 0.24
* Fixed broken 4/8m ExpandoTubes.
* Added a battery to the Module Base.
* Increased KAS container range of Module Base.

#### Version 0.18.3 - KSP Version 0.23.5
* Updated SCANsat configs.
* Added a Texture Replacer config to fix an issue with zero resources.
* Switched alternate animations to FireSpitter.

#### Version 0.18.2 - KSP Version 0.23.5
* Fixed config typo for recyclables.

#### Version 0.18.1 - KSP Version 0.23.5
* Re-uploaded the new version.

#### Version 0.18.0 - KSP Version: 0.23.5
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
* New concept - Efficiency Parts. Cases (like the Greenhouse) where you need more space, not faster construction (you can't make food grow faster). Flat ground increases efficiency (100%) per module, minimum 1. Applies to Kerbitat and Aeroponics Modules (formerly Greenhouse).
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