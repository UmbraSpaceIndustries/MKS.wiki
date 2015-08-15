_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_

* [Resource Detection](#detection)
* [Resource Extraction](#extraction)
    * [MK-V Regolith Sifter](#mkv_sifter)
    * [MEU-500 Drill](#mks_drill_01)
    * [MEU-750 Drill](#mks_drill_02)
* [UKS Extractable Resources](#resources)

---

## <a name="over" />Overview

Players using UKS will eventually get into a position where their bases will need to be supported by extra resources. The easiest, best, and most cost effective way to supply your UKS bases will be to find and extract resources from the planetary body you build your ground base on. 

Players will use these extracted resources to keep their bases supplied with little or no extra shipments from KSC. This is also an effective way to support an Oribtal base in the same SOI the farther away they venture from Kerbin, reducing the need to send and wait for shipments from Kerbin. 

Below is some information on where resources can be found in the environment, as well as how to detect and find these resources, and how to extract these resources with UKS parts.

_Note: With version 1.0 KSP has introduced stock `Ore` resource and a basic resource extraction and conversion system. UKS does not use this stock KSP `Ore` resource or the stock extraction and conversion system. Although the UKS system works in a similar but more advanced way than the stock system. Therefore KSP stock resource extraction and conversion is not covered here, but is covered on the_ [KSP Wiki] (http://wiki.kerbalspaceprogram.com/wiki/Ore).

---

For information on resource production, please view this visual guide for all resource conversion processes available in UKS in the [Flowcharts](https://github.com/BobPalmer/MKS/wiki/Resources:-Conversion-Flowcharts) page.

For detailed information on dealing with Life Support with UKS visit the [Life Support](https://github.com/BobPalmer/MKS/wiki/Life-Support) page.

For detailed information on the stats of all UKS Resources visit the [Resource Stats Page.](https://github.com/BobPalmer/MKS/wiki/Resources:-Stats)

---

## <a name="detection" />Resource Detection

The resource detection generally used is the same stock resource detection method in KSP, and used in the same manner as same manner as for stock `Ore`, except we will be looking for different resources. The stock system uses 3 parts to accomplish a full analysis of resources present on any planetary body in the Kerbol System. The [M700 Survey Scanner] (http://wiki.kerbalspaceprogram.com/wiki/M700_Survey_Scanner) and [M4435 Narrow-Band Scanner] (http://wiki.kerbalspaceprogram.com/wiki/M4435_Narrow-Band_Scanner) are stock parts that can be used in a polar orbit to locate surface resources and concentrations and display them as an overlay on the map. Simply put them in an acceptable orbit of the planetary body you wish to scan and then select the scanner on the vessel and cycle through which resource to display. It will offer every resource it is capable of scanning for. 

The M700 is used to give a general idea of what resources are present, while the M4435 can also be used while landed and is used to give a slightly more detailed idea of how much is present. To get more exact readings on how high of a concentration of a resource is actually present, a Surface scanner such as the sto Surface Scanning Module, or the ScanOmatic soil sampler from UKS must be used while landed. 

Each resource is tied to a biome and once you find data on any biome those resources will be present in the same concentrations in that same type of biome across the planetary body. Any biome could possibly contain, one or more resources, or even if unlucky no resources. This is generated randomly for each new game and varies for every one. 

UKS also works with SCANsat which offers a more immersive resource scanning experience and more detailed mapping options. Its a slightly more complex method than stock and has a few different options on how it can function. This is not discussed here but you can find info in the [SCANsat thread] (http://forum.kerbalspaceprogram.com/threads/80369) or the [SCANsat github here.](https://github.com/S-C-A-N/SCANsat)

Below is a nice step by step approach thanks to a post in the MKS thread from Admac. This outlines an approach to finding a nice area for resource extraction and base construction, as well as a few tips on what to look for in a site.

The scanning is a bit tricky
 
* Build a small satellite to put the M700 Survey Scanner into a polar orbit of the body you're looking for resources on. Be sure to include some decent EC storage and solar panels, plus an antenna so the data it gets can be transmitted if you want the data to be viewable from the KSC tracking station.
* Once established in an acceptable orbit, deploy the scanner and perform a scan. This will give you a basic idea of what resources are present, and where higher and lower concentrations are, though its not highly detailed. 
* Turn on the overlays in map mode, and find a spot that is bright in things you care about to choose an area for further exploration.
* Land a rover/hopper with the narrow band scanner in the spot you chose. 
* Take a surface reading. (Doesn't matter with what, there are three science parts that'll do it)
* Look at narrow band scanner UI, find a spot with better concentrations of things you care about, drive/hop there
* Repeat until you are feeling good and have found a suitable spot for your mining.
* Land your base as close as you can to your rover.


Things to look for in a site
* Either Ore or Karbonite is 100% essential, since you'll need a supply of LFO for new launches and Loghub transfers.
* MetalicOre and Substrate and Minerals, in roughly equal quantities. All that matters is the lowest of the three, since that'll govern your production.
* Water Uranite and a second fuel resource don't really matter at all, and can be ignored in your initial base.
* Landing near (within 100 meters of) a biome border allows you to use proxy logistics to mine from 2 different biomes in one base. making a finding a high yield site easier/possible.
* Finding MetalOre/Substrate in the same biome is preferable, to maximize drill efficiency. 



## <a name="extraction" />Resource Extraction

Three drills are provided for the extraction of UKS resources:

### <a name="mkv_sifter" />MK-V Regolith Sifter [Minerals/MetallicOre/Substrate/Water]
* Stock unlock: Tier 4 Advanced Construction; CTT unlock: Tier 7 Short-Term Habitation

The MK-V Regolith Sifter is a low-efficiency excavator for `Minerals`, `MetallicOre`, `Substrate`, and `Water`. It can only be used by a scientist and only works with surface concentrations of 2.5% or higher. The extraction rate is a function of the resource concentration at that location. Extraction will consume `ElectricCharge` and will continue even when the vessel is out of focus and under warp. 

### <a name="mks_drill_01" />MEU-500 Drill [MetallicOre/Substrate/Uraninite]
* Stock unlock: Tier 7 Advanced Science Technology; CTT unlock: Tier 7 Advanced Science Technology

The MEU-500 pulse drill can be used to excavate `MetallicOre`, `Uraninite`, and `Substrate` from planetary surfaces. The extraction rate is a function of the resource concentration at that location. Extraction will consume `ElectricCharge` and will continue even when the vessel is out of focus and under warp. 

### <a name="mks_drill_02" />MEU-750 Drill [Water/Minerals]
* Stock unlock: Tier 7 Advanced Science Technology; CTT unlock: Tier 7 Advanced Science Technology

The MEU-750 pulse drill can be used to excavate `Water` and `Minerals` from planetary surfaces. As with the MEU-500, the extraction rate is a function of the resource concentration at that location. Extraction will consume `ElectricCharge` and will continue even when the vessel is out of focus and under warp.

Ensure that there is sufficient storage for extracted resources. 

---

## <a name="resources" /> UKS Extractable Resources

Certain resources can be extracted from the environment in KSP, these resources can be found in the atmosphere (A), in the water (W), in the crust (C), and in space (S). Resources are biome-specific, and some biomes may not contain certain resources. Further, the concentration of resources varies within each biome and will change with each save game. Some locations will have higher concentrations of each resource than other locations. This will affect the rate of resource extraction.

_Note: All of these resources can be shipped in from the KSC as well. Though eventually you will want to be extracting these resources at your base's location._

This is accurate as of Community Resource Pack (version 0.4.3)

Resource      | Biome                | Frequency   | Quantity
--------------|----------------------|-------------|--------------
Water         | Kerbin Crust         | 100%        | <50
Water         | Kerbin Water         | 100%        | 90
Water         | Kerbin Atmosphere    | 100%        | 1-20
Water         | Laythe Crust         | 100%        | <50
Water         | Laythe Water         | 100%        | 10-90
Water         | Laythe Atmosphere    | 100%        | 1-20
Water         | Duna Poles           | 100%        | 5-20
Water         | Global Crust         | 20%         | <10
Water         | Global Water         | 20%         | <50
Water         | Global Atmosphere    | 20%         | <50
Water         | Global Space (0.2km-2km of body) | 20%         | <0.5
Substrate     | Kerbin Crust         | 100%        | < 10
Substrate     | Global Crust         | 70%         | < 10
MetallicOre   | Kerbin Crust         | 100%        | < 10
MetallicOre   | Global Crust         | 70%         | < 10
Minerals      | Kerbin Crust         | 100%        | < 10
Minerals      | Global Crust         | 70%         | < 10
Uraninite     | Kerbin Crust         | 100%        | < 10
Uraninite     | Global Crust         | 70%         | < 10
_NOTE: There are no resources on Jool. Global also applies to asteroids._


