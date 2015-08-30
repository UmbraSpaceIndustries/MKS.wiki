# Logistics

UKS comes with several methods for transferring resources between vessels. This page describes them.
Valid as of UKS 0.31.6.

## Rover Logistics

This method is initiated by UKS Resource Converter Modules (for example the Aeroponics module)
It transfers resources from other vessels to the vessel with the Converter Module.
As a prerequisite, a logistics rover (mass <= 3 ton) must be within a 100m radius.

Resources that are checked for transferring are:
* Input resources of the converter Module (no Machinery and ElectricCharge). It does not matter, if the converter is acticated or not.
* Supplies, Food, Water, Oxygen, ElectricCharge; only if the vessel has crew on board.

Resources are only transferred, if the current fill-level is below 50%.
Resources are drawn from other vessels that are within a range of 750m.

## PDU Logistics

## Proxy Logistics

## Orbital Logistics

## Maintenance

## Resource Distributor
