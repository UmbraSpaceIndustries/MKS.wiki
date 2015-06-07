##<a name="usi-ls">Life Support in USI Kolonization System (UKS)
This is based on [USI Life Support Alpha](http://forum.kerbalspaceprogram.com/threads/116790-1-0-USI-Life-Support-ALPHA-0-1-0-2015-04-27) version 0.1.2. TAC Life Support is covered below and is not current for KSP 1.0.2.

* [USI Life Support](#usi-ls)
* [USI Life Support Flowchart](#usi-ls-flow)
* [TAC Life Support](#tac-ls)

##<a name="usi-ls">USI Life Support for USI Kolonization System (UKS)
USI Life Support is a simplified life support system that relies on two resources to keep your kerbals alive:
* Electric Charge (EC)
* _Supplies_, or Nutritional Organic Meal Substitute (N.O.M.S.) to your kerbals.

EC is simply the electric charge which is part of the stock game (solar panels, batteries, etc). Kerbals require 0.01 EC per minute which is very little. A small battery will keep a kerbal alive for many, many days. 
Supplies are provided by USI Life Support containers. Kerbals consume 1.08 supplies per day (0.00005 per second) and produce 1.08 units of mulch per day (0.00005 per second).

Kerbals can go 15 days without supplies without incident. After 15 days, non-exceptional kerbals (Jeb, Bill, Bob, Valentina - those in orange suits) will simply stop working. They'll stay in their seat but they won't EVA, they won't command the ship - they'll act like tourists. Once provided supplies, they'll return to work. Orange-suited kerbals consume supplies, but they'll never quit. Additionally, on Kerbin kerbals will not strike if below 50km altitude. They will still consume resources but will happily keep working. Assume they find some berries to eat if they run out of food. No need to manage supplies for ground bases and most atmospheric craft on Kerbin. 

### Parts in USI Life Support Install
* Life Support MiniPak: 100 supplies (92 kerbal-days), surface mount
* Life Support Tank (1.25): 500 supplies (462 kerbal-days), inline mount
* Life Support Tank (2.5): 4,500 supplies (4,166 kerbal-days), inline mount
* Life Support Tank (3.75): 15,000 supplies (13,888 kerbal-days), inline mount
* Nom-O-Matic 5000 Greenhouse: Produces supplies using mulch, EC

### Parts in USI Kolonization Install
* Pioneer Module (OKS/MKS): Produces supplies using mulch, EC and machinery
* Aeroponics Module (OKS/MKS): Produces organics using mulch, EC and machinery
* Kerbitat Module (OKS/MKS): Produces supplies using organics, EC and machinery
Kolonization modules must be staffed and efficiency bonuses govern total throughput, but not conversion ratios. 

### Resource Economics
Supplies are part of a simple resource loop: {supplies} -> {mulch} -> {organics} -> {supplies}

Kerbals automatically produce one unit of mulch for each unit of supplies consumed. Mulch needs to be stored in a suitable container such as the Pioneer Module, otherwise it's purged as its produced. Mulch can be immediately recycled back to supplies using only EC in a Nom-O-Matic 5000 Greenhouse Module with a 50% efficiency rate and can process as much mulch as a single kerbal produces. Nom-O-Matic does not need to be staffed and does not benefit from _workload efficiency_ bonuses. 

Component             | EC        | Supplies  | Mulch     | Organics  
----------------------|-----------|-----------|-----------|-----------
Kerbal                |   0.01    | -0.0005   |  0.0005   |           
Greenhouse            |   3.0     |  0.00025  | -0.0005   |           
Pioneer (OKS/MKS)     |   6.0     |  0.0001   | -0.0002   |           
Aeroponics (OKS/MKS)  |  12.0     |           | -0.00005  |  0.000045 
Kerbitat (OKS/MKS)    |  12.0     |  0.0001   |           | -0.0001   

In terms of _economic efficiency_, the following recycling economies are possible:
* `{supplies, EC} -> kerbal -> {mulch, EC} -> Nom-O-Matic Greenhouse -> {supplies}`  
50% _economic efficiency_ at converting supplies to supplies. Requires a modest amount of EC to power greenhouse. Does not require staffing, 1 Nom-O-Matic will convert 1 kerbal in mulch.
* `{supplies, EC} -> kerbal -> {mulch, EC} -> Pioneer Module Greenhouse -> {supplies}`  
50% _economic efficiency_ at converting supplies to supplies. Requires a twice as much EC as Nom-O-Matic, can scale to support up to 10 kerbals worth of mulch but _workload efficiencies_ come into play and may be difficult to operate efficiently early on and will require staffing.
* `{supplies, EC} -> kerbal -> {mulch, EC} -> Aeroponics Module Greenhouse -> {organics, EC} -> Kerbitat Habitat -> {supplies}`  
90% _economic efficiency_ at converting supplies to supplies. Requires nearly 100x as much EC as Nom-O-Matic, can scale to support dozens of kerbals worth of mulch but _workload efficiencies_ come into play but can operate with very little staffing later in game. Requires far more R&D and a more complex vessel to achieve.

A 50% economic efficiency will double the initial supply. 100 units of supplies will produce 50 units after one recycling generation, another 25 after the 2nd, 12.5 after the 3rd. In the end 200 units of supplies can be consumed. At 90% economic efficiency 100 units of supplies will allow 1000 units to be consumed. 

###<a name="usi-ls-flow">Resource Flow as of USI-LS 0.1.2 and UKS 0.30.4
<img src='https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_life_support.svg'>

There is currently no fully closed loop cycle without some form of ongoing resource extraction. Surface access to water and substrate is required for self-sustaining colonies.

##<a name="tac-ls">TAC Life Support for OKS/MKS:
(http://forum.kerbalspaceprogram.com/threads/40667-0-24-2-TAC-Life-Support-v0-10-29).

### Short Version

Just want to know how to keep your Kerbals alive, read this. If you want more details skip to the sections below.

In order to keep Kerbals alive, you will need
* 1 [[Aeroponics Module|Aeroponics Module]] with 350 [[Machinery|Resources#machinery]]
* 1 [[Kerbitat(tm)|Kerbitat(tm)]] with 350 [[Machinery|Resources#machinery]]
* for MKS: 1 [[Inflatable Agriculture Module|Inflatable Agriculture Module]] per 2 Kerbals and 1 [[Inflatable Habitation Module|Inflatable Habitation Module]] per 2 Kerbals
* for OKS: 1 [[OKS Agricultural Module|OKS Agricultural Module]] per 5 Kerbals and 1 [[Habitation Ring|Habitation Ring]] per 10 Kerbals
* An initial amount of [[Food|Resources#food]], [[Oxygen|Resources#oxygen]] and [[Water|Resources#water]]
* 1 [[Colony Control Center (C3)|Colony Control Center (C3)]] with a stack of [[SpareParts|Resources#spareparts]]
* A stack of [[SpareParts|Resources#spareparts]]
* Enough Energysupply to keep the Modules running (a rough estimation is 4 Energy per second and Kerbal)

### Long Version

### Overview

To survive, Kerbals need each (Kerbin-)Day
* Water (0,242 u)
* Oxygen (37,01 u)
* Food (0,366 u)
* Electricity

and they produce each (Kerbin-)Day:
* WasteWater (0,308 u)
* CarbonDioxide (31,97 u)
* Waste (0,033 u)

USI Kolonization Systems provide Converters to extend Life Support.
* [[Aeroponics Module|Aeroponics Module]]
* [[Kerbitat(tm)|Kerbitat(tm)]]

### Resources Flows

There are three recycling circuits for each pair of the needed/produced Resources.

These circuits are self sustaining. You do not need to add additional resources to keep them going.

### Water

The [[Purify|Aeroponics Module#Purify]] Converter of the Aeroponics Module can convert WasteWater back to Water.

[![Water Circuit](http://i.imgur.com/Ubs5LQp.png)](https://github.com/mhoram-kerbin/USI-Kolonization-Systems-Resources/tree/master/LifeSupport)
### Oxygen

The [[Greenhouse|Aeroponics Module#Greenhouse]] Converter of the Aeroponics Module can convert CarbonDioxide back to Oxygen.

[![Oxygen Circuit](http://i.imgur.com/oav811L.png)](https://github.com/mhoram-kerbin/USI-Kolonization-Systems-Resources/tree/master/LifeSupport)

### Food

The Food Circuit is a little bit more complex than the other two.

It requires both the [[Aeroponics Module|Aeroponics Module]] and [[Kerbitat(tm)|Kerbitat(tm)]].

The values of this chart are taken from TAC LS v0.9.x, but the used modules are the same.

[![Food Circuit](http://i.imgur.com/wlB2048.png)](https://github.com/mhoram-kerbin/USI-Kolonization-Systems-Resources/tree/master/LifeSupport)

### Additional Resources

While the essential Life-Support-Resources are in a closed circuit, the processing will need additional Resources to function.

* [[PunchCards|Resources#punchcards]]
* [[SpareParts|Resources#spareparts]]
* Energy

### Efficiency

[[Aeroponics Module|Aeroponics Module]] and [[Kerbitat(tm)|Kerbitat(tm)]] can support an unlimited number of Kerbals based on the number of available
* [[Inflatable Agriculture Modules|Inflatable Agriculture Module]] and [[Inflatable Habitation Modules|Inflatable Habitation Module]] for MKS
* [[OKS Agricultural Modules|OKS Agricultural Module]] and [[Habitation Rings|Habitation Ring]] for OKS

A rough estimation is that for MKS, a single Inflatable Agriculture Module with a single Inflatable Habitation Module can support 2 Kerbals. For OKS, two Agricultural Modules and a Habitation Ring will support 10 Kerbals.

For MKS you can easily calculate how many Kerbals can be supported. Look at the efficiency of the Kerbitat(tm) and Aeroponics Module (in %), take which one is smaller, divide it by 100% and multiply it by 2. So for each 50%, one Kerbal can be sustained.