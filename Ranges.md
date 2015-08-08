# UKS Ranges

_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_.

In UKS for different functionalities different ranges are applied.

[![Ranges infographic](https://cloud.githubusercontent.com/assets/5959600/9073103/700c063e-3aff-11e5-8979-3857105ce6c4.png)](https://github.com/mhoram-kerbin/USI-Kolonization-Systems-Resources/releases/tag/v1.1)


## Colony Range

For the calculation how happy Kerbals are, it is tested, how many Kerbals there are within the Colony Range (100m). Fewer than 5 Kerbals induce a significant penalty.

## Depot Range

Wireless Logistics for Resources (with the exception of Electricity) is only applied, if there is a vessel within the Depot Range (150m) that has a _ModuleResourceDistributor_ Part (notably the Logistics Rover).

## Logistics Range

The Logistics Range (750m) is the maximal distance to other vessels from wich resources (with the exception of electricity) is drawn by Wireless Logistics.

## Power Range

Wireless Logistics for Electricity is only applied, if there is a vessel within the Power Range (2km) that has a _ModulePowerDistributor_ Part (notably the [UKS Power Distribution Unit](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#pdu) and the [MK-V Scout-200 Power Pack](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_PowerPack))

The Power Range (2km) is also the maximal distance to other vessels from which Electricity is drawn by Wireless Logistics.

## Efficiency Part Range

The efficiency of converters depends on Efficiency Parts. All efficiency parts on vessels within the Efficiency Part Range (500m) are taken into account.

## Proxy Logistics Range

Parts that have the _ProxyLogistics_ Module (notably the UKS Inflatable Logistics Module (ILM)) engage in Proxy Logistics with other _ProxyLogistics_ parts within the Proxy Logistics Range (500m).

Performing Maintainance will draw Resources from vessels with a _USI_ModuleResourceWarehouse_ module and push Resources to vessels with a _USI_ModuleCleaningBin_ module within the Proxy Logistics Range (500m).