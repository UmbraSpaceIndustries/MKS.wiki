*Status as of UKS v0.40.3*

UKS contains many systems within in, some of which depend on other mods, or change based on which mods are installed.  This site lists all dependencies and connections.

While UKS should be compatible with most other addons, there are a few exceptions.  
[Quoting RoverDude](http://forum.kerbalspaceprogram.com/threads/79588?p=2160319&viewfull=1#post2160319): "I make it a point not to be actively incompatible with anything"

#Bundled - Must-Haves!

## [Community Resource Pack](http://forum.kerbalspaceprogram.com/threads/91998)  
UKS uses resources as defined in the CRP, and so is required and bundled with UKS.

## [Firespitter](http://forum.kerbalspaceprogram.com/threads/24551)
The contents of UKS containers can be switched via FS, and will not work without.

## [Module Manager](http://forum.kerbalspaceprogram.com/threads/55219)
This is the thing that makes most mods possible, and allows you to dynamically modify parts upon loading.

#Compatible & Recommended

## Umbra Space Industries [Catalog](http://bobpalmer.github.io/UmbraSpaceIndustries/)
All other USI mods are explicitly supported and encouraged as they extend the UKS design space considerably and are built from the ground up to work with each other.  Specifically: 
* USI-LS is heavily used by UKS players for their [[life support]], and UKS parts are designed with USI-LS in mind
* Karibou and Malemute rovers provide Resource Distribution [[Logistics|Functions:-Logistics]]
* Karbonite and Karbonite+ have supported Kontainer options
* Asteroid Recycling Technologies provide tools for asteroidal bases
* All USI parts have a unified design philosophy and aesthetic

## [Connected Living Space](http://forum.kerbalspaceprogram.com/threads/122126):  
UKS provides CLS-configs for its parts, so Kerbals can move about according to those rules.

## [Extraplanetary Launchpads](http://forum.kerbalspaceprogram.com/threads/59545)  
UKS has parts contained within it, in its own style, which provide EPL functionality.  These parts require EPL be installed to function in this way.  However, all EPL parts other than the survey stake and mallet are nonessential to UKS, and can be deleted if the player does not wish to use them.  
[Quoting RoverDude](http://forum.kerbalspaceprogram.com/threads/79588?p=2070167&viewfull=1#post2070167): "you can kill all parts other than the survey stake and mallet"

##Kerbal Attachment System [(KAS)](http://forum.kerbalspaceprogram.com/index.php?/topic/83468-112-kerbal-attachment-system-kas-057/), Kerbal Inventory System [(KIS)](http://forum.kerbalspaceprogram.com/index.php?/topic/101928-112-kerbal-inventory-system-kis-129/), & [OSE Workshop](http://forum.kerbalspaceprogram.com/index.php?/topic/97537-11-ose-workshop-kis-addon-v0130-20160426/)
These are three mods that build off of each other in order.  All UKS parts are encouraged to be used with KAS to assemble a base on-site, and you can't use Kerbitrail FlexOTube without it.  KIS allows you to pack those parts into shipping Kontainers provided with UKS, and even move MK-V modules around!  Finally, OSE Workshop allows you to build parts on-site with UKS workshops and resource chains.  All three are highly recommended for a full base-building experience! 

##[Infernal Robotics](http://forum.kerbalspaceprogram.com/index.php?/topic/104535-112-magic-smoke-industries-infernal-robotics-202/)
"This mod introduces robotics parts to the game, letting you create moving or spinning contraptions that just aren't possible under stock KSP."  This can make off-world Kolony building easier, not to mention opening up design space previously not possible, like walking Kolonies.

# Compatible

##[ScanSAT](http://forum.kerbalspaceprogram.com/index.php?/topic/72679-112-scansat-v161-real-scanning-real-science-at-warp-speed-may-2-2016/)
Revamping the resource scanning mechanic, SCANsat allows you to get detailed maps of UKS resources and using UKS parts in a way more realistic than stock KSP.

##Near Future Electrical ([NFE](http://forum.kerbalspaceprogram.com/index.php?/topic/47786-112-near-future-technologies-may-10-most-stuff-updated/))
Adding large batteries in underused form factors, nuclear reactors to fuel your Kolonies, and capacitors for those high-density storage needs, NFE has its own config bundled with UKS to allow compatibility. 
 

## [RasterPropMonitor](http://forum.kerbalspaceprogram.com/index.php?/topic/105821-105-rasterpropmonitor-still-putting-the-a-in-iva-v0242-24-december-2015/)
A way to use IVA for more data, RPM is compatible, but may cause [lag](http://forum.kerbalspaceprogram.com/index.php?/topic/72032-105-usi-kolonization-systems-mksoks-03112-20151109/&do=findComment&comment=2388452) with the Karibou Rover.  Additionally, not all parts have properly working IVA's, so won't work with RPM.

## [Snacks!](http://forum.kerbalspaceprogram.com/threads/90841)
Not supported anymore with [EZ-Snack Oven](http://forum.kerbalspaceprogram.com/threads/92309), but it is compatible with UKS.  
If installed, you can produce Snacks by converting `Ore` into `Snacks`.

## [TAC Life Support](http://forum.kerbalspaceprogram.com/threads/40667)

UKS comes with a MM-config [file that adjusts all converters](http://forum.kerbalspaceprogram.com/threads/79588?p=1967757&viewfull=1#post1967757) to the TAC-LS cycle.
However you will need to bring your own storage containers.  
In order to store TAC-LS resources in UKS modules, you have to change them with [MM-configs](http://forum.kerbalspaceprogram.com/threads/55219).

###TAC-USI support (alpha) for 0.50.0

Created by forum user [Paul23](http://forum.kerbalspaceprogram.com/index.php?/profile/120544-paul23/)
The patch is still quite barebones: many USI parts become quite useless together with TAC (kerbitat etc). I have chosen to not do a 1-on-1 conversion of supplies -> (food/water/oxygen) with the agroponics. Rather the agroponics provides food and a small amount of oxygen. Actually the food/(co2 -> o2) distribution depends on the way you create the food (cultivate etc). I've done this to keep a bit in the spirit of both USI and TAC: different resources and a tree to produce those.

I've also updated all containers, the non liquid containers contain food & waste. The liquid containers contain water/wastewater/oxygen/carbondioxide. To keep the same number of days/container for resources I had to "nerf" the amount of water by a huge amount. (Otherwise MKS would overshine any of the TAC water containers by a magnitude of 100) - however i might change this back if it interferes too much with USI itself.

[Download](https://dl.dropboxusercontent.com/u/61559928/USI_TAC.7z)

Please contact forum user [Paul23](http://forum.kerbalspaceprogram.com/index.php?/profile/120544-paul23/) with any feedback or issues.

#Not Compatible

## Kerbalism
See here: http://forum.kerbalspaceprogram.com/index.php?/topic/72032-113-usi-kolonization-systems-mksoks-0404/&do=findComment&comment=2777658