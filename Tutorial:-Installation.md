*Valid as of UKS V0.40.2*

For the installation of UKS you might run into some corner cases. This page navigates you through most of the problems.

# Overview

UKS can be installed manually or via CKAN.
It is recommended to use the manual method, since CKAN can cause inconsistencies in the installation.

# Manual Installation

## Download
Get the Installation zip from one of the USI-official sites:  
[USI mod catalog](http://bobpalmer.github.io/UmbraSpaceIndustries/)  
[Dropbox](https://www.dropbox.com/sh/1fsuzvl35s2gppt/AAD8kNgBm6rO9m4paXmwuqA0a)

## Extract 
Extract the contents of the GameData folder in the Zip into the folder KSP_INSTALLATION_DIR/GameData.

## Verify
Make sure that you have the following items in KSP_INSTALLATION_DIR/GameData:
- 000_USITools
- CommunityResourcePack
- Firespitter
- Squad
- UmbraSpaceIndustries
- ModuleManager.X.X.X.dll

and that you have the following items in KSP_INSTALLATION_DIR/GameData/UmbraSpaceIndustries:
- Kolonization
- Kontainers
- ReactorPack
- UKS

If one of them is missing, then you have a first indication that something went wrong. In most cases it is better (read: faster, less errorprone) to start with a fresh KSP installation and perform a reinstallation of UKS.

# Manual Upgrade

1. delete Kolonization and Kontainers from KSP_INSTALLATION_DIR/GameData/UmbraSpaceIndustries
2. delete 000_USITools, CommunityResourcePack & ModuleManager.X.X.X.dll from KSP_INSTALLATION_DIR/GameData
3. re-install according to the above [instructions](#manual-installation)
4. verify that files in KSP_INSTALLATION_DIR/GameData/firespitter are consistent (no multiple dll's)

# CKAN installation

CKAN installations are not recommended and will not receive support.
If you have a problem after installing UKS with CKAN, please make sure that the problem also happens in a manual installation before reporting it to the forum thread.

#Old Version Installation
With the release of Kerbal Space Program 1.1 there have been a number of people requesting to know if the current versions of the Umbra Space Industries mods are still compatible with KSP 1.0.5.  They are not.  However, all of the older versions of the USI mods are still available for download from their respective github repositories.

Here are links to the last versions of each mod that are still compatible with KSP 1.0.5.

* USI Kolonization Systems - https://github.com/BobPalmer/MKS/releases/tag/0.33.9.0
* USI Life Support - https://github.com/BobPalmer/USI-LS/releases/tag/0.3.15.0
* Asteroid Recycling Technologies - https://github.com/BobPalmer/ART/releases/tag/0.7.2.0
* Exploration Pack - https://github.com/BobPalmer/ExplorationPack/releases/tag/0.4.5.0
* Freight Transport Technologies - https://github.com/BobPalmer/FTT/releases/tag/0.4.5.0
* Karbonite - https://github.com/BobPalmer/Karbonite/releases/tag/0.6.8.0
* Karbonite Plus - https://github.com/BobPalmer/KarbonitePlus/releases/tag/0.5.3.0
* Karibou - https://github.com/BobPalmer/Karibou/releases/tag/0.1.3.0
* MKS-LITE - https://github.com/BobPalmer/MKS-LITE/releases/tag/0.3.3.0
* Nuclear Rockets - https://github.com/BobPalmer/NuclearRockets/releases/tag/0.1.2.0
* Sounding Rockets - https://github.com/BobPalmer/SoundingRockets/releases/tag/0.3.4.0
* USI Survivability Pack - https://github.com/BobPalmer/SrvPack/releases/tag/0.3.2.0