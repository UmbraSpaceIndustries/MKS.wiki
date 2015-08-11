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

The stock [M700 Survey Scanner] (http://wiki.kerbalspaceprogram.com/wiki/M700_Survey_Scanner) and [M4435 Narrow-Band Scanner] (http://wiki.kerbalspaceprogram.com/wiki/M4435_Narrow-Band_Scanner) can locate surface resources and concentrations in the same manner as for `Ore` and display them as an overlay on the map. Select the scanner on the vessel and cycle through which resource to display. It will offer every resource it is capable of scanning for. UKS also supports [SCANsat] (http://forum.kerbalspaceprogram.com/threads/80369) which offers a more immersive resource scanning experience and more detailed mapping options.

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


