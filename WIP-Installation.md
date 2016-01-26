*Valid as of UKS V0.32.2*

For the installation of UKS you might run into some caveeats. This page navigates you through most of the problems.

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
3. install according to the instructions in the [installation section](#manual-installation)
4. verify that files in KSP_INSTALLATION_DIR/GameData/firespitter are consistent (no multiple dll's)

## Special note for updating from 0.31.6 to 0.31.7:

[The Bahamuto style drills have been replaced with reskinned stock drills. NOTE!!! THIS WILL CAUSE SHIPS WITH THE OLD DRILLS TO LEAP INTO THE AIR!!! DETACH OLD DRILLS OR HILARITY MAY ENSUE!](http://forum.kerbalspaceprogram.com/threads/79588?p=2201466&viewfull=1#post2201466)


# CKAN installation

CKAN installations are not recommended and will not receive support.
If you have a problem after installing UKS with CKAN, please make sure that the problem also happens in a manual installation before reporting it to the forum thread.