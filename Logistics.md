_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_.

# Logistics

UKS comes with several methods for transferring resources automatically and manually between vessels. This page describes them.

All methods perform transfers even if the resources are locked ([#188](https://github.com/BobPalmer/MKS/issues/188)).

## Rover Logistics

This method is initiated by UKS MKSModule parts. (for example the [Aeroponics module](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#aeroponics-module))
It pulls resources from other vessels to the initiating vessel.
As a prerequisite, a [logistics rover](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MiniRover) with a [pilot](http://wiki.kerbalspaceprogram.com/wiki/Pilot) and a maximal mass of 3 ton must be within a 150m radius.

Resources that are checked for transferring are:
* Input resources of of all UKS converter Modules in this part (no Machinery or ElectricCharge); it does not matter, if the converters are activated or not.
* Supplies, Food, Water, Oxygen; only if the vessel has crew on board.

Resources are only transferred, if the current fill-level is below 50%.
Resources are drawn from other vessels that are within a range of 750m.

## Power logistics on version 0.31.12


The [MK-V Power Packs](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_PowerPack) will distribute power to any mks converters and drills in a 500 radius. This method is initiated by UKS MKSModule parts. (for example the [Aeroponics module](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#aeroponics-module)). It transfers ElectricCharge from  or  that are within a 2km range to the initiating vessel. This happens only if there is an UKS converter module with ElectricCharge as input resource in the part or if there is crew on the vessel.

ElectricCharge is only transferred if the current fill-level is below 50%.

With the introduction of reactors, the new [PDU](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#power-distribution-unit) won't produce energy, and is more lightweight than its previous version. In order to transmit power over long distances you need a) a vessel with an [engineer](http://wiki.kerbalspaceprogram.com/wiki/Engineer) and equipped with a [PDU](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#power-distribution-unit) and b) have the the remote vessel equipped with a [MK-V Power Packs](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_PowerPack). No plutonium is needed here since it will be receiving power only. 

This setup should cover anything under physics range, but due to game limitations power won't get further than that. 

In case you have an old PDU placed before the new [PDU](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#power-distribution-unit) came into existance it will still work as previously, since it has its own separate internal ID.

## Proxy Logistics

Proxy Logistics happens between "UKS Inflatable Logistics Module (ILM)" parts.

When a resource is drained completely from an ILM, 1% of the capacity is pulled from other ILM's within a range of 2km.

**Be aware that this does not apply to the "[MK-V Inflatable Logistics Module](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#mk-v-inflatable-logistics-module)", although they have a very similar name!**

## Orbital Logistics

With orbital logistics it is possible to transfer resources between two vessels within the same [SOI](http://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence).

There is a slightly outdated [[detailled description|Logistics-Hub]] available.

## Maintenance

[Engineers](http://wiki.kerbalspaceprogram.com/wiki/Engineer) can perform maintenance on certain UKS parts (converter parts that have storage space for Machinery or EnrichedUranium). This is done during [EVA](http://wiki.kerbalspaceprogram.com/wiki/Extra-Vehicular_Activity) by activating the "Perform maintenance" action in the contextmenu of the part.

Machinery and EnrichedUranium are pulled from Warehouses (\*) within 500m to the targeted part.

## Resource Distributor

UKS contains a Resource Distributor module that can draw a specified resource from warehouses (\*) within 500m to the current vessel. As of v0.31.6 this functionality is not used in UKS.

# Comparison of the ranges

[![Ranges infographic](https://cloud.githubusercontent.com/assets/5959600/9680794/bcecac1c-52f9-11e5-9765-bd7baa91b1d6.png)](https://github.com/mhoram-kerbin/USI-Kolonization-Systems-Resources/releases/tag/v1.1)

***
(\*) Warehouses are all Kontainers and basically all UKS-parts that can store resources.
