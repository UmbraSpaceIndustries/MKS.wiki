# UKS Ranges

_This is accurate as of [USI Kolonization Systems (UKS)](http://forum.kerbalspaceprogram.com/threads/79588) version 0.31.6_.

In UKS for different functionalities different ranges are applied.

[![Ranges infographic](https://cloud.githubusercontent.com/assets/5959600/9006221/1262c87e-3785-11e5-88fc-02c8850ae5b5.png)](https://github.com/mhoram-kerbin/USI-Kolonization-Systems-Resources/releases/tag/v1.1)


## Colony Range

For the calculation how happy Kerbals are, it is tested, how many Kerbals there are within the Colony Range (100m). Fewer than 5 Kerbals induce a significant penalty.

## Depot Range

Proxy Logistics for Resources (with the exception of Electricity) is only applied, if there is a vessel within the Depot Range (150m) that has a _ModuleResourceDistributor_ Part (notably the Logistics Rover and the [UKS Pioneer Module (Surface)](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#pioneer)).

## Logistics Range

The Logistics Range (750m) is the maximal distance to other vessels from wich resources (with the exception of electricity) is drawn by Proxy Logistics.

## Power Range

Proxy Logistics for Electricity is only applied, if there is a vessel within the Power Range (2km) that has a _ModulePowerDistributor_ Part (notably the [UKS Power Distribution Unit](https://github.com/BobPalmer/MKS/wiki/MK-II-%E2%80%93-Life-Support#pdu) and the [MK-V Scout-200 Power Pack](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_PowerPack))

The Power Range (2km) is also the maximal distance to other vessels from which Electricity is drawn by Proxy Logistics.

## Efficiency Part Range

The efficiency of converters depends on Efficiency Parts. All efficiency parts on vessels within the Efficiency Part Range (500m) are taken into account.