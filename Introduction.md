Modular Kolonization System

A world leader in corrugated paper products, Green Mesa Industries is now applying their formidable boxing and packaging skills into their latest product - the Modular Kolonization System - a series of interlocking modules for building long-term, self sustaining colonies on other planets and moons.

What it does:

MKS introduces a series of parts specifically designed to provide self-sustaining life support for multiple Kerbals for users of TAC-Life Support.  While the parts will function without TAC-LS, the design is centered around providing an appropriate challenge where players will weight the costs, risks, and rewards of supplying missions exclusively with carried life support supplies, or in making the investment in a permanent colony.

Design goals:
* Provide an option to build 100% self-sufficiency, but provide this at a significant cost in both time and effort in line with the reward.
* Add the capability of having parts that can be launched as lightweight packages, then 'built out' in-situ.
* Build a mechanism that forces part dependencies.  For example, to get food the player must build a Kerbitat, which requires biomass from a greenhouse, and both of which require a central colony hub to operate.
* Include resource exploitation through a mechanism that forces the player to choose their colonial sites carefuly, and situate them with easy access to resources due to transportation costs.
* Keep things at a very high abstraction level.  There are already excellent mods that do a better job showcasing the science of in-situ resource gathering (KSP Interstellar) and biology (BioMass+).  The sweet spot of MKS is in construction and logistics management over a fairly abstracted system of resources.
* Leverage existing add-ons where possible, and do this with minimal dependencies.  MKS has dependencies to TAC for the TACGenericConverter (which I sub-class to add more features to), and to Kethane for resource exploitation.

How it works:
Players will first launch their colony hub.  This structure is the central management core for the colony, and a single hub can control about 20 different colony structures.  They can then expand to include other modules such as construction hubs, terraformers, habitation modules, and greenhouses.  Most of these are too heavy when complete to land easily (most will end in the 20t-50t range on completion), but can be fitted out in-situ from lighter shells (usally around 6t).

The player must then manage either extracting the raw materials on site or shipping them in, and can make choices on where it makes sense to ship finished goods, or exploit the resources of nearby celestial bodies.  

Phase 1 has a very light supply chain - material harvesting -> construction parts -> terraforming -> greenhouses -> habitats (and food generation).  Phase 2 will add refining and manfacturing to the mix, making colony building much more efficient provided the player is willing to invest in infrastructure.  

Where is development?

The code is done, as are the initial models.  Since my blender skills are pretty weak, I'm starting off by deriving from the FusTek modules (plus it's a nice compatibility for docking ports, adapters, hubs, etc.), but the intent long term will be to support alternate part models.  Currently I am doing some initial testing, but since colonies take several game years to build (and have a host of logistical challenges by design) it's a bit of a bear.  Thus far it has mostly been balancing and slight tweaks, since the code changes are light and appear to be working well.  I plan on releasing an experimental version after .24 to ensure compatability.

What's next?

Mostly working on the phase 2 modules, additional balancing, etc. Once that is done, I'll move on to phase 3, which introduces the idea of catastrophic events to your colonies (earthquakes, space madness, plagues, mechanical failures, etc.) giving players good replay value and turning MKS into a quasi-mission spawner.  Additionally, once currency is worked into the game and properly exposed, there will be the option of returning manufactured goods and resources back to Kerbin for cash.

What do I need help with?
As noted, I'm pretty lousy at blender but very good at C#, so any modders who want to horse trade models for code, or if someone is interested in joining forces and helping me on the model side, I am all ears :)

License:

This parts pack is licenced under Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0), which in layman's terms means:
 - You are permitted to use, copy, redistribute my work as-is
 - You may remix your own derivatives (new models, alternative textures), and release them under your own name
 - You must credit the following people when publishing your derivatives in the download and forum posts: Alex "fusty" Sterling (Original FusTek Karmony parts), Robin "sumghai" Chang (FusTek Station Parts Expansion), Taranis Elsu (TAC Life Support), ZZZ (greenhouse part), RoverDude (MKS parts, KolonyTools dll)