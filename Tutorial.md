Probably the easiest way to cover getting started is to walk through what' required to both create and run a simple colony.  We'll hit on a couple of key resources and concepts along the way.

**Parts:**
While our Colony will not be self sufficient, it will help serve as the starting point for greater things.  So to that end, we'll need a central hub, a Construction Hub to build stuff, a Terraformer to make soil and purify our water, and one Kerbitat and one Greenhouse per Kerbal.  Once done, the colony will be able to meet it's life support needs, but we'll still need to ship in supplies until we can get a manufacturing base up.

So with that, let's get started!

**ConstructionParts:**
One of the core ideas with MKS is that you can deploy very light, non-functional shells and then build them out with parts built in-situ.  Construction Parts are the heavies of these, and most modules will shave 20 tons off of your launch payload if you choose to build these on site.  These are non-consumed resources, but must be present for the various generators to function.  All MKS modules require 250 of these.

**PunchCards:**
These represent your ability to control and manage a large numbe of MKS modules.  Each module consumes at least one punch card per day, and punch cards are produced by the ColonyHub module.  Think of them as computing power from the hub's central core.

**General Module characteristics**
Each module is light (at less than 1.5T), and contains both a basic probe core (but no SAS), and 10K worth of batteries.  This allows you to easily use unmanned modules for autonomous colony setup.  In later phases, having crewed modules and workshops will dramatically affect conoly production rates (allowing you to support more Kerbals with less resources, and build stuff faster), but for initial testing you could technically depoly the entire colony unmanned provided you needed no EVAs for hookup.

**The Colony Hub:**
This is going to be the first module you build, and is one of two that you will need to bootstrap with ConstructionParts.  Reason being that you can't build these without another operational Colony Hub (at least not very easily).  The good news is that once you have one colony hub and one construction hub in place, you can keep making parts for the rest of your modules.  

The Colony Hub has a single generator: Control.  This just takes electric charge and kicks out new punch cards.  A single hub produces enough PunchCards to support up to 25 standard MKS modules.

**The Construction Hub:**
This is the other 'bootstrap' module you'll need, unless you plan on shipping hundreds of tons of pats to your colony.  The option to forego this is valid (for example, if you had a construction base in orbit around minmus, it may be easier to ferry parts planetside for a new colony instead of set up new infrastructure), but it's going to make for some very heavy and slow going, and fully loaded modules are very difficult to land in planets or moons with heavier gravity.

The Construction Hub has two generators - Construct and Assemble.  We'll be working with the Construct generator for now.  This converter takes in minerals and ore and produces ConstructionParts that can then be used to enable multiple modules.  Because MKS modules are so light (less than 2 tons, and that includes the batteries), it sometimes makes sense to figure out how large your colony will be (i.e. eight modules are required to support three Kerbals with life support), then use existing construction hubs to build more construction hubs until by the end of the construction phase of your colony, you have as many construction hubs as you will have modules in your finished colony.  You can then decomission the construction hubs and use their parts to outfit other modules.

Construction hubs require Minerals and Ore to build construction parts.  These resources are explored and mined in exactly the same way as Kethane.  Because you will need a LOT of these (i.e. about 40K of each and over two years of time to build eight construction modules), you will want to try to situate your colony at a place where you have easy access to these resources.

**Resource Detection:**
MKS uses Kethane to detect resources on planets.  Ore, Minerals, and Water have all been added to the list of detectable items.  Additionally, the install includes Module Manager configs to add these new resources to the diffent Kethane drills and detectors.  Detection and extraction is exactly the same as Kethane.

**The Terraformer**
Probably your next module will be a terraformer.  This is needed to create another resource, EnrichedSoil, required for greenhouses.  Like ConstructionParts, this part must be present for the module to work, but is not consumed.  The Terraformer takes surface substrate and mixes it with water and compost (both of which must either be shipped in, or created with algae from a BioLab) to make soil.  To keep things simple, you may want to just ship in compost and water for your first greenhouse, since the majority of the weight comes from the aggregate, and space algae takes a very long time to grow, but either option is valid.

Terraformers have two generators:  Cultivate, which combines substrate, compost, and water into EnrichedSoil, and Purify, which takes the waste water from your plants and kerbals and uses organic purifiers to produce clean water.  As a result, Terraformers have roles both in initial colonization setup and ongoing maintenance.

**The Greenhouse**
A single greenhouse can create enough biomass to feed a single kerbal.  Note that Kerbals cannot eat biomass - it has to be transformed into food with a Kerbitat.  Additionally, you will need a Terraformer operating it's Purify generator to convert your wastewater to water.  A Terraformer can support approximately five Kerbals and their attendant greenhouses. 

Greenhouses have a single generator that takes in compost, CO2, and water and produces BioMass, oxygen, and wastewater.  Hence you will still need a terraformer to get clean water back, and will also need a Kerbitat module to convert biomass into food.

**The Kerbitat**
This is the main habitation module for your Kerbal.  It's main function is to convert biomass into food, and waste into compost.  You will still need a greenhouse for oxygen generation (one per kerbal), and a terraformer to purify the water.  As noted above, the usual ratio is 1:1 for Kerbals to Kerbitats, and Kerbals to Greenhouses, with 5:1 for terraformers (that is, a single terraformer, five greenhouses, and five kerbitats can support five kerbals).  

Kerbitats have TWO generators - Habitat to turn BioMass into food, and Composter to turn Waste into Compost.  You will want to activate both of these.

**The BioLab**  
You'll probably only use this in the event of wanting to generate biomass without Kerbals feeding the system with waste and co2.  Two exampled would be the building of centralized farming, and another would be that once you get into manufacturing later, you will need extra biomass to create polymers. A BioLab can generate enough CO2 and Compost to support a single greenohouse, but will require water (which is turned into wastewater), and planetary substrate.

**The Storage Hut**
This is just a module for the storage of various MCS specific components.

**Finishing it up**
By the time you have all of the modules above in place and connected (via docking ports, KAS, etc.) you should end up with an operational hub, a remaining operational terraformer, and one greenhouse and one kerbitat per Kerbal.  Using this setup you will be able to support up to 10 Kerbals, but will still need to ferry in ColonySupplies.  

Luckilly, if you can set up a manufacturing base, you can eliminate this requirement and be able to support your colony indefinitely only using planetary resources.  At the most advanced level (green colonization) you would add in recyclers and shut down mining operations and would end up with a fully contained and self sustaining system.

