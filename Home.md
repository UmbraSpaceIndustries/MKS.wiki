A world leader in corrugated paper products, Umbra Space Industries is now applying their formidable boxing and packaging skills into their latest product - the Modular Kolonization System - a series of interlocking modules for building long-term, self sustaining colonies on other planets and moons.

### What it does:
MKS introduces a series of parts specifically designed to provide self-sustaining life support for multiple Kerbals for users of TAC-Life Support.  While the parts will function without TAC-LS, the design is centered around providing an appropriate challenge where players will weigh the costs, risks, and rewards of supplying missions exclusively with carried life support supplies, or in making the investment in a permanent colony.  That being said, this is not just a single greenhouse part (although food production is part of the mod).  Rather, it brings an entire colonization end-game to KSP in a fun and challenging way.

### Design goals:
* Provide an option to build 100% self-sufficiency, but provide this at a significant cost in both time and effort in line with the reward.
* Add the capability of having parts that can be launched as lightweight packages, then 'built out' in-situ.
* Build a mechanism that forces part dependencies.  For example, to get food the player must build a Kerbitat, which requires biomass from a greenhouse, and both of which require a central colony hub to operate.
* Include resource exploitation through a mechanism that forces the player to choose their colonial sites carefully, and situate them with easy access to resources due to transportation costs.
* Keep things at a very high abstraction level.  There are already excellent mods that do a better job showcasing the science of in-situ resource gathering (KSP Interstellar) and biology (BioMass+).  The sweet spot of MKS is in construction and logistics management over a fairly abstracted system of resources.
* Leverage existing add-ons where possible, and do this with minimal dependencies.  MKS has dependencies to TAC for the TACGenericConverter (which I sub-class to add more features to), and to Kethane for resource exploitation.

### How it works:
Players will first launch their colony hub.  This structure is the central management core for the colony, and a single hub can control about 20 different colony structures.  They can then expand to include other modules such as construction hubs, terraformers, habitation modules, and greenhouses.  Most of these are too heavy when complete to land easily (most will end in the 20t-50t range on completion), but can be fitted out in-situ from lighter shells (usually around 2t).

The player must then manage either extracting the raw materials on site or shipping them in, and can make choices on where it makes sense to ship finished goods, or exploit the resources of nearby celestial bodies.

For more info, be sure to check out the [FAQ](https://github.com/BobPalmer/MKS/wiki/FAQ) as well as the [walkthrough](https://github.com/BobPalmer/MKS/wiki/Walkthrough).  

### Where is development?
We are at release!  The core functionality, including Proximity Logistics, Efficiency, and all of the core parts are now at a state where the mod can stand on it's own for an initial launch.

### What's next?
Crew health and psychology.  Skill specialty and custom uniform textures.  Larger structures and larger models.  An optional event system where you have to respond to plagues, mechanical failures, and other unfortunate events.  Integration with the contract system, and methods for exploiting your colonies for profit!

### License:
MKS is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license, which in layman's terms means:
* You are permitted to use, copy and redistribute my work as-is.
* You may remix your own derivatives (new models, alternative textures, etc.) and release them under your own name.
* You may not use the material for any commercial purposes.
* You must use the same license as the original work.
* You must credit the following people when publishing your derivatives in the download and forum posts: TaranisElsu (TAC Life Support), RoverDude (MKS parts, KolonyTools dll), Garibaldi2257 (Inline Resource Tank).
 