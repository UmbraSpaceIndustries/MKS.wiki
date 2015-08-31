# UKS Logistic Ranges

_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_.

In UKS for different functionalities different ranges are applied.

**Proxy Logistic Range and Warehouse Range are not yet corrected in this picture!**

[![Ranges infographic](https://cloud.githubusercontent.com/assets/5959600/9157470/17dcf3ca-3eff-11e5-9dd1-55d1c6f19963.png)](https://github.com/mhoram-kerbin/USI-Kolonization-Systems-Resources/releases/tag/v1.1)


## Depot Range

Rover Logistics for Resources (with the exception of Electricity) is only applied, if there is a vessel within the Depot Range (150m) that has a _ModuleResourceDistributor_ Part (notably the Logistics Rover).

## Logistics Range

The Logistics Range (750m) is the maximal distance to other vessels from wich resources (with the exception of electricity) is drawn by Rover Logistics.

## Power Range

Rover Logistics for Electricity is only applied, if there is a vessel within the Power Range (2km) that has a _ModulePowerDistributor_ Part (notably the [UKS Power Distribution Unit](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#pdu) and the [MK-V Scout-200 Power Pack](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_PowerPack))

The Power Range (2km) is also the maximal distance to other vessels from which Electricity is drawn by Rover Logistics.

## Proxy Logistics Range

Parts that have the _ProxyLogistics_ Module (notably the UKS Inflatable Logistics Module (ILM)) engage in Proxy Logistics with other _ProxyLogistics_ parts within the Proxy Logistics Range (2km).

## Warehouse Range

Performing Maintainance will draw Resources from vessels with a _USI_ModuleResourceWarehouse_ module and push Resources to vessels with a _USI_ModuleCleaningBin_ module within the Warehouse Range (500m).