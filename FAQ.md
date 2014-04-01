### How do I make food?
A [Kerbitat](https://github.com/BobPalmer/MKS/wiki/Kerbitat)'s Habitat generator can convert [Biomass](https://github.com/BobPalmer/MKS/wiki/Biomass) to [Food](https://github.com/BobPalmer/MKS/wiki/Food).
[Biomass](https://github.com/BobPalmer/MKS/wiki/Biomass) is created by a [Greenhouse](https://github.com/BobPalmer/MKS/wiki/Greenhouse) module.
A [Greenhouse](https://github.com/BobPalmer/MKS/wiki/Greenhouse) module requires a [Kerbitat](https://github.com/BobPalmer/MKS/wiki/Kerbitat) to supply it's [compost](https://github.com/BobPalmer/MKS/wiki/Compost) via the Compost generator and a [Terraformer](https://github.com/BobPalmer/MKS/wiki/Terraformer) to supply [water](https://github.com/BobPalmer/MKS/wiki/Water) via it's Purify generator.  

You can see a diagram of this process on the [Life Support](https://github.com/BobPalmer/MKS/wiki/Life-Support) wiki page.

### What is EnrichedSoil?
[Enriched Soil](https://github.com/BobPalmer/MKS/wiki/Enriched-Soil) is a [non-consumed resource](https://github.com/BobPalmer/MKS/wiki/Non-Consumed-Resource) needed to operate a [Greenhouse](https://github.com/BobPalmer/MKS/wiki/Greenhouse) or a [BioLab](https://github.com/BobPalmer/MKS/wiki/Biolab).

### How do I make EnrichedSoil?
[Enriched soil](https://github.com/BobPalmer/MKS/wiki/Enriched-Soil) is made via a [Terraformer](https://github.com/BobPalmer/MKS/wiki/Terraformer)'s Cultivate generator (or added via tweakables).  It requires [Substrate](https://github.com/BobPalmer/MKS/wiki/Substrate), [water](https://github.com/BobPalmer/MKS/wiki/Water), and [Compost](https://github.com/BobPalmer/MKS/wiki/Compost).
[Substrate](https://github.com/BobPalmer/MKS/wiki/Substrate) and [water](https://github.com/BobPalmer/MKS/wiki/Water) can be located and mined in the same way as Kethane. 
[Compost](https://github.com/BobPalmer/MKS/wiki/Compost) is made via a [BioLab](https://github.com/BobPalmer/MKS/wiki/BioLAb)'s Algae generator, and also requires [Substrate](https://github.com/BobPalmer/MKS/wiki/Substrate) and [Water](https://github.com/BobPalmer/MKS/wiki/Water).

![](http://i.imgur.com/hOrwiC7.png?1)

### What are ConstructionParts?
[ConstructionParts](https://github.com/BobPalmer/MKS/wiki/ConstructionParts) are a non-consumed resource required for all MKS generators.  They represent the equipment and structure inside of the light MKS shell.  They can either be added via tweakables (if weight is not an issue), or to conserve weight for long journeys, can be built in-situ.  Modules without the appropriate number of [ConstructionParts](https://github.com/BobPalmer/MKS/wiki/ConstructionParts) (750 for most modules) will be unable to operate.  [ConstructionParts](https://github.com/BobPalmer/MKS/wiki/ConstructionParts) must be transferred between parts manually - they do not flow.  Modules that do not require the normal 750 [ConstructionParts](https://github.com/BobPalmer/MKS/wiki/ConstructionParts) include the [Colony Hub](https://github.com/BobPalmer/MKS/wiki/Colony-Hub) and [Construction Hub](https://github.com/BobPalmer/MKS/wiki/Construction-Hub) (none required), and the [Greenhouse](https://github.com/BobPalmer/MKS/wiki/Greenhouse) (only 500 required).

### How do I build ConstructionParts?
[ConstructionParts](https://github.com/BobPalmer/MKS/wiki/ConstructionParts) are built by the [Construction Hub](https://github.com/BobPalmer/MKS/wiki/Construction-Hub), and require [Ore](https://github.com/BobPalmer/MKS/wiki/Ore)
 and [Minerals](https://github.com/BobPalmer/MKS/wiki/Minerals).  [Ore](https://github.com/BobPalmer/MKS/wiki/Ore) and [Minerals](https://github.com/BobPalmer/MKS/wiki/Minerals) can be scanned and mined similar to Kethane.  

### What are ColonySupplies?
ColonySupplies are a consumable used by every MKS generator.  They represent wear and tear on equimpent and the non-life support supplies of a colony.  A module without ColonySupplies will not be able to operate.

### How do I build ColonySupplies?
Colony Supplies have the longest supply chain of any of the MKS resources.  They are built by an AssemblyPlant which combines Robotics, Computers, and ModularParts to make ColonySupplies.  An overview of the entire manufacturing chain can be found in the aticle on [manufacturing](https://github.com/BobPalmer/MKS/wiki/Manufacturing).

### My module says 'Not attached to xxx' and won't work!
Modules work in pairs - an MKS Module with an interchangeable top (so that there can be both inline and non-inline models without cluttering up the VAB parts catalog).  See [MKS Modules](https://github.com/BobPalmer/MKS/wiki/MKS-Modules) for more info.
