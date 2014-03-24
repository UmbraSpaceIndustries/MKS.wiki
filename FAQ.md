### How do I make food?
A Kerbitat's Habitat generator can convert Biomass to Food.
Biomass is created by a Greenhouse module.
A Greenhouse module requires a Kerbitat to supply it's compost via the Compost generator and a Terraformer to supply water via it's Purify generator.

### What is EnrichedSoil?
Enriched Soil is a non-consumed resource needed to operate a Greenhouse or a BioLab.

### How do I make EnrichedSoil?
Enriched soil is made via a Terraformer's Cultivate generator (or added via tweakables).  It requires Substrate, water, and Compost.
Substrate and water can be located and mined in the same way as Kethane. 
Compost is made via a BioLab's Algae generator, and also requires Substrate and Water.

### What are ConstructionParts?
ConstructionParts are a non-consumed resource required for all MKS generators.  They represent the equipment and structure inside of the light MKS shell.  They can either be added via tweakables (if weight is not an issue), or to conserve weight for long journeys, can be built in-situ.  Modules without 250 ConstructionParts will be unable to operate.  ConstructionParts must be transferred between parts manually - they do not flow.

### How do I build ConstructionParts?
ConstructionParts are built by the ConstructionHub, and require Ore and Minerals.  Ore and Minerals can be scanned and mined similar to Kethane.  The ConstructionHub is generally one of two modules (ColonyHub is the other) that you have to bootstrap by tweaking or shipping in ConstructionParts.

### What are ColonySupplies?
ColonySupplies are a consumable used by every MKS generator.  They represent wear and tear on equimpent and the non-life support supplies of a colony.  A module without ColonySupplies will not be able to operate.

### How do I build ColonySupplies?
Colony Supplies have the longest supply chain of any of the MKS resources.  They are built by an AssemblyPlant which combines Robotics, Computers, and ModularParts to make ColonySupplies.  An overview of the entire manufacturing chain can be found in the aticle on [manufacturing](https://github.com/BobPalmer/MKS/wiki/Manufacturing).

### My module says 'Not attached to xxx' and won't work!
Modules work in pairs - an MKS Module with an interchangeable top (so that there can be both inline and non-inline models without cluttering up the VAB parts catalog).  See [MKS Modules](https://github.com/BobPalmer/MKS/wiki/MKS-Modules) for more info.
