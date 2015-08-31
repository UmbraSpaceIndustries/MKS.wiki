# Logistics

UKS comes with several methods for transferring resources between vessels. This page describes them.
Valid as of UKS 0.31.6.

## Rover Logistics

This method is initiated by UKS Resource Converter Modules (for example the Aeroponics module)
It transfers resources from other vessels to the vessel with the Converter Module.
As a prerequisite, a logistics rover (mass <= 3 ton) with a pilot must be within a 100m radius.

Resources that are checked for transferring are:
* Input resources of the converter Module (no Machinery and ElectricCharge). It does not matter, if the converter is activated or not.
* Supplies, Food, Water, Oxygen; only if the vessel has crew on board.

Resources are only transferred, if the current fill-level is below 50%.
Resources are drawn from other vessels that are within a range of 750m.

## Electricity Logistics

This method is initiated by UKS Resource Converter Modules (for example the Aeroponics module)
It transfers ElectricCharge from PDU or MK-V Power Packs that are within a 2km range to the vessel with the Converter Module. An engineer must be in the PDU or on the Vessel of the MK-V Power Pack.

This happens only if ElectricCharge is an input resource of the converter or if there is crew on the vessel.
ElectricCharge is only transferred, if the current fill-level is below 50%.

## Proxy Logistics

Proxy Logistics happens between "UKS Inflatable Logistics Module (ILM)" parts.

The resources of the ILM's are balanced with other ILM's within a range of 2km.

**Be aware that this does not apply to the "MK-V Inflatable Logistics Module", although they have a very similar name!**

## Orbital Logistics

With orbital logistics it is possible to transfer resources between two vessels within the same SOI.

There is a [[detailled description|Logistics-Hub]] available.

## Maintenance

Engineers can perform maintenance on certain UKS parts (mostly the converter parts). This is done during EVA by activating the "Perform maintenance" action in the contextmenu of the part.

Machinery and EnrichedUranium are pulled from Warehouses within 500m to the targeted part.
Recyclables and DepletedUranium are pushed to Warehouses within 500m from the targeted part.

## Resource Distributor

UKS contains a Resource Distributor module that can draw a specified resource from warehouses within 500m to the current vessel. As of v0.31.6 this functionality is not used in UKS.