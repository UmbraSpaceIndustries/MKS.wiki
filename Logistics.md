_**This needs to have the table of modules reconciled with MKS 0.50**_

***

An illustrated version of the below guide is [also available online](http://i.imgur.com/1SUCH9x.png) or as an [in-game help manual (requires KIS).](https://www.dropbox.com/s/ibr4rb4shr6ucer/LogisticsGuide.zip?dl=0)

In MKS, Logistics is the process of moving things from one vessel (the Warehouse) to another (the Consumer).  This can happen via many different methods each with their own ranges and requirements, but all logistics use the same basic mechanism.  Regardless of the specific method's range, a few things must be true.  The Consumer must have the LogisticsConsumer module, the Warehouse must have the ResourceWarehouse module, and they must be within range.  **Consumers will also only request resources if they are below 50%**, will never request more than 10% of their capacity at a time, will never request Machinery, and will only request EC if they are hooked up into a proper Power Coupling/Distribution network.

## Scavenging (150m)

![ScavangeDiag](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/diagrams/scavanging.png)

When a vessel is short on stuff, the Kerbals can grab what they need from nearby vessels and debris.

Example: If your base is running out of life support, just drop a box of stuff nearby, and it will automatically be transferred into your ship as necessary!

## Resource Distribution (2 km)

![ResouceDist](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/diagrams/resource%20dist.png)

Sometimes you need stuff from far away. Even without dedicated storage of their own, these vessels can relay resources between parts within range so long as they are piloted. Qualifying rover parts include the Karibou Expedition Rover cockpit, and the surface Pioneer Module. 

Example: Your mining rig is over a kilometer away from your processing plant. Just toss a qualifying rover in range of both, and resources will flow automatically to the ship that needs them.

## Distribution Warehouses (2 km)

![DistroWarehouse](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/diagrams/Distribution%20Warehouses.png)

Sometimes you want to share resources across a lot of bases or vessels in an area. Distribution Warehouses are special parts that automatically "level" resources between themselves and other Distribution Warehouses every 10 seconds.  Note that the Distribution Warehouses function best when attached to a vessel with active converter to refill the resources that are distributed.

Example: You have a mining base next to a farming base, and want to make sure your miners always have life support supplies. Just connect a warehouse with Supplies storage on each using docking ports or KAS, and as your farm's warehouse fills up, it will automatically transfer a bunch of its stuff to the warehouse on your mining base (where the supplies are consumed).

Qualifying Parts: everything with a ModuleDistributedWarehouse, so the MK-V Inflatable Storage Module and the bigger MKS Inflatable Logistics Module, as well as 3.75m-5m Kontainers & Cylindrical Tanks, but not the spherical tanks. Note that some parts may have an 'Enable Warehouse' ui action, but are not self leveling warehouses, only those parts listed above can do self leveling.

## Planetary Logistics (Surface-Wide)

![PlanetaryDiag](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/diagrams/Planetary%20Logistics.png)

Sometimes the stuff you want is on the other side of the planet. And sometimes you make so much stuff that you run out of a place to put it. Planetary Logistics is like a giant warehouse shared by every vessel on the planet, and uses special warehouses that can tap into planetary storage (which is infinite!).

If the warehouse has too much stuff, it puts it in storage. If it has too little, it pulls it out. There's a GUI where you can see how much stuff you have in the giant global warehouse. Requires a piloted Logistics Module for the craft to take part.

##Summary
A chart is provided below listing all Resource Warehouses currently implemented, as well as if they possess additional functionality. 

Part|Planetary Logistics|Distribution Warehouse  
----------------|-------------------------------|------------------------------  
MKS ILM (Inflatable Logistics Module)|X|X|X  
MK-V ISM (Inflatable Storage Module) | |X|X  
MK-V Saddle Tank|||X  
MK-V Supply Redi-Pak|||X  
Mk-III Nuclear Fuel Processor*|||X |X  
Nuclear Fuel Container|||X  
Nuclear Waste Container|||X  
UKS Octagonal Landing Module|||X  
UKS Integrated Mobile/Module Base|||X  
UKS Power Distribution Unit*|||X |X  
Kontainer Tank (01.25m) | | |X  
Kontainer Tank (02.5m) | | |X  
Kontainer Tank (03.75m) | |X |X  
Kontainer Tank (05m) |X |X |X   
Kontainer Tank - Round (all sizes)|||X  
Kontainer Tank - Cluster (all sizes)||X|X
Kontainer (01.25m) | | |X  
Kontainer (02.5m) | | |X  
Kontainer (03.75m) |X |X |X  
Kontainer (05m) |X |X |X   
Kontainer - Flat (all sizes) |||X
*=Logistics Consumer

Logistics Consumers are listed below.  These are the only parts which can initiate a pull request. 
* MK-V: 'Scout" Colony Pod, 'Koala' Colony Hub, Power-Pack, Sifter, Smelter, Workshop, Agriculture, Crusher, 
* OKS: Aeroponics, Pioneer, Habitation Ring, Kerbitat, Workshop, Workspace
* MKS: Aeroponics, Pioneer, Kerbitat, PDU, Workspace
* Mk-III: Akademy, Fabricator, Nuclear Fuel Processor, Refinery, Sifter, 
* MEU Drills, Light Globe
* Stock: Radial Drill, Fuel Cell Array, ISRU's
* All parts with command capabilities


## Power Distribution (500m or 2 km)

![PDUDiag](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/diagrams/PDU.png)

Power is important too! Power distribution lets you send power from a "power distributor" (crewed by an engineer) to lots of vessels within range. Just like you need outlets in your hours to plug your power cords into, vessels will need a power coupler to tap into your power distribution network.  Example: rather than having separate power sources (RTGs, solar, etc.) for your smaller vessels around the base, just wire them into one giant power source (like a nuclear reactor) and save on part count!

The small Power Pack and Power Coupler will distribute (and receive) power within 500 meters, while the larger Power Distribution Unit and ad-hoc Microwave Power Tranceiver will distribute (and receive) power within 2000 meters. 

Power couplers are included in the following, which use the Power Distributor for their range unless noted:
* MkV: 'Scout' Command Pod & Power-Pack (500m)
* MK-III: Akademy, Fabricator, Nuclear Fuel Processor, Refiner, Sifter
* (Duna-Class) MKS: Aeroponics, Pioneer, Kerbitat, and PDU (2000m)
* Light Globe(250m), Microwave Power Transceiver (2000m)  
* Stock Fuel Cell Array (500m)
