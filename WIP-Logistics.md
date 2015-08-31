# Logistics

UKS comes with several methods for transferring resources between vessels. This page describes them.
Valid as of UKS v0.31.6.

## Rover Logistics

This method is initiated by UKS Resource Converter Modules (for example the [Aeroponics module](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#aeroponics-module))
It transfers resources from other vessels to the vessel with the Converter Module.
As a prerequisite, a logistics rover (mass <= 3 ton) with a [pilot](http://wiki.kerbalspaceprogram.com/wiki/Pilot) must be within a 150m radius.

Resources that are checked for transferring are:
* Input resources of the converter Module (no Machinery or ElectricCharge). It does not matter, if the converter is activated or not.
* Supplies, Food, Water, Oxygen; only if the vessel has crew on board.

Resources are only transferred, if the current fill-level is below 50%.
Resources are drawn from other vessels that are within a range of 750m.

## Electricity Logistics

This method is initiated by UKS Resource Converter Modules (for example the [Aeroponics module](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#aeroponics-module))
It transfers ElectricCharge from [PDU](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#power-distribution-unit) or [MK-V Power Packs](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_PowerPack) that are within a 2km range to the vessel with the Converter Module. An engineer must be in the [PDU](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#power-distribution-unit) or on the Vessel of the [MK-V Power Pack](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_PowerPack).

This happens only if ElectricCharge is an input resource of the converter or if there is crew on the vessel.
ElectricCharge is only transferred, if the current fill-level is below 50%.

## Proxy Logistics

Proxy Logistics happens between "UKS Inflatable Logistics Module (ILM)" parts.

When a resource is drained completely from an ILM, 1% of the capacity is pulled from other ILM's within a range of 2km.

**Be aware that this does not apply to the "[MK-V Inflatable Logistics Module](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#mk-v-inflatable-logistics-module)", although they have a very similar name!**

## Orbital Logistics

With orbital logistics it is possible to transfer resources between two vessels within the same [SOI](http://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence).

There is a [[detailled description|Logistics-Hub]] available.

## Maintenance

[Engineers](http://wiki.kerbalspaceprogram.com/wiki/Engineer) can perform maintenance on certain UKS parts (mostly the converter parts). This is done during [EVA](http://wiki.kerbalspaceprogram.com/wiki/Extra-Vehicular_Activity) by activating the "Perform maintenance" action in the contextmenu of the part.

Machinery and EnrichedUranium are pulled from Warehouses within 500m to the targeted part.

## Resource Distributor

UKS contains a Resource Distributor module that can draw a specified resource from warehouses within 500m to the current vessel. As of v0.31.6 this functionality is not used in UKS.