## Life Support in USI Kolonization System (UKS)
This is based on [USI Life Support Alpha](http://forum.kerbalspaceprogram.com/threads/116790) version 0.1.2. TAC Life Support is covered below and is not current for KSP 1.0.2.

* [USI Life Support](#usi-ls)
* [USI Life Support Flowchart](#usi-ls-flow)
* [TAC Life Support](#tac-ls)

---
## <a name="usi-ls">USI Life Support for USI Kolonization System (UKS)
USI Life Support is a simplified life support system that relies on two resources to keep your Kerbals alive:
* `ElectricCharge`
* `Supplies`, or Nutritional Organic Meal Substitute (N.O.M.S.) to your Kerbals.
* `Mulch`, a byproduct of `Supplies` consumption which can be recycled back into `Supplies`.

`ElectricCharge` is simply the electric charge which is part of the stock game (solar panels, batteries, etc.). Kerbals require 0.01 `ElectricCharge` per minute which is very little. A small battery will keep a Kerbal alive for many, many days. 
`Supplies` are provided by USI Life Support containers. Kerbals consume 1.08 `Supplies` per day (0.00005 per second) and produce 1.08 units of `Mulch` per day (0.00005 per second).

Kerbals can go 15 days without `Supplies` without incident. After 15 days, non-exceptional Kerbals (Jeb, Bill, Bob, Valentina - those in orange suits) will simply stop working. They'll stay in their seat but they won't EVA, they won't command the ship - they'll act like tourists. Once provided `Supplies`, they'll return to work. Orange-suited Kerbals consume `Supplies`, but they'll never quit. Additionally, on Kerbin Kerbals will not strike if below 50km altitude. They will still consume resources but will happily keep working. Assume they find some berries to eat if they run out of food. No need to manage `Supplies` for ground bases and most atmospheric craft on Kerbin. 

### Parts in USI Life Support Install
* Life Support MiniPak: 100 `Supplies` (92 Kerbal-days), surface mount
* Life Support Tank (1.25): 500 `Supplies` (462 Kerbal-days), inline mount
* Life Support Tank (2.5): 4,500 `Supplies` (4,166 Kerbal-days), inline mount
* Life Support Tank (3.75): 15,000 `Supplies` (13,888 Kerbal-days), inline mount
* Nom-O-Matic 5000 Greenhouse: Produces `Supplies` using `Mulch`, `ElectricCharge`

### Parts in USI Kolonization Install
USI Kolonization adds two additional resources:

* `Organics`, an intermediary stage in the `Mulch` to `Supplies` process, can also be produced in-situ using `Water` and `Substrate`
* `Fertilizer`, used in some early conversion cycles and for more efficient `Organics` production. Can only be sourced at KSC and cannot be produced in the field.

And several new converter modules:

* [[MK-V Agricultural Module|MK V – Exploration#MKV_AgModule]]: Produces `Organics` using `Mulch`, `ElectricCharge`, `Fertilizer`, and `Machinery`
* [[MK-V Habitation Module|MK V – Exploration#MKV_HabModule]]: Produces `Supplies` using `Organics`, `ElectricCharge`, and `Machinery`
* [[Pioneer Module (OKS/MKS)|MK II – Life Support#pioneer]]: Produces `Supplies` using `Mulch`, `ElectricCharge` and `Machinery`
* [[Aeroponics Module (OKS/MKS)|MK II – Life Support#aeroponics]]: Produces `Organics` using `Mulch`, `ElectricCharge` and `Machinery`
* [[Kerbitat Module (OKS/MKS)|MK II – Life Support#kerbitat]]: Produces `Supplies` using `Organics`, `ElectricCharge` and `Machinery`

Kolonization modules must be staffed and efficiency bonuses govern total throughput, but not conversion ratios. 

### Resource Economics
`Supplies` are part of a simple resource loop: `Supplies` -> `Mulch` -> `Organics` -> `Supplies`. `Fertilizer` is used in some loops for greater `Mulch` -> `Organics` efficiency and for early unlock converters. 

Kerbals automatically produce one unit of `Mulch` for each unit of `Supplies` consumed. `Mulch` needs to be stored in a suitable container such as the Pioneer Module, otherwise it's purged as its produced. `Mulch` can be immediately recycled back to `Supplies` using only `ElectricCharge` in a Nom-O-Matic 5000 Greenhouse Module with a 50% efficiency rate and can process as much `Mulch` as a single Kerbal produces. Nom-O-Matic does not need to be staffed and does not benefit from _workload efficiency_ bonuses. 

![Life Support Production](https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_life_support.svg)

###<a name="usi-ls-flow">Resource Flow as of USI-LS 0.1.2 and UKS 0.31.4
In terms of _economic efficiency_, the following recycling economies are possible:
* 50% _economic efficiency_ at converting `Supplies` to `Supplies`. Requires a modest amount of `ElectricCharge` to power greenhouse. Does not require staffing, 1 Nom-O-Matic will convert 1 Kerbal in `Mulch`.
* 50% _economic efficiency_ at converting `Supplies` to `Supplies`. Requires a twice as much `ElectricCharge` as Nom-O-Matic, can scale to support up to 10 Kerbals worth of `Mulch` but _workload efficiencies_ come into play and may be difficult to operate efficiently early on and will require staffing.
* 90% _economic efficiency_ at converting `Supplies` to `Supplies`. Requires nearly 100x as much `ElectricCharge` as Nom-O-Matic, can scale to support dozens of Kerbals worth of `Mulch` but _workload efficiencies_ come into play but can operate with very little staffing later in game. Requires far more R&D and a more complex vessel to achieve.
* 120% _economic efficiency_ at converting `Supplies` to `Supplies` with consumption of `Fertilizer`. `Fertilizer` can only be sourced from KSC and therefore must be shipped to colonies, but can significantly extend resources as 1 unit of `Fertilizer` can convert 20 units of `Supplies` into 24 units of `Supplies`. Be aware that some excess `Supplies` storage space may be needed or careful planning to prevent dumping of `Mulch`. 

A 50% economic efficiency will double the initial supply. 100 units of `Supplies` will produce 50 units after one recycling generation, another 25 after the 2nd, 12.5 after the 3rd. In the end 200 units of `Supplies` can be consumed. At 90% economic efficiency 100 units of `Supplies` will allow 1000 units to be consumed. 

A 200 unit supply of `Fertilizer` can turn 100 units of `Supplies` into 24,000 units of `Supplies` which can then be extended to 240,000 units of `Supplies` with a 90% economic efficiency process.

There is currently no fully closed loop cycle without some form of ongoing resource extraction. Surface access to `Water` and `Substrate` is required for self-sustaining colonies. `Fertilizer` can have a dramatic impact on extending even modest resource amounts if used wisely. 

---
##<a name="tac-ls">TAC Life Support for OKS/MKS:
[TAC Life Support](http://forum.kerbalspaceprogram.com/threads/40667).
The information described below is updated up to MKS 0.30, and most things have changed since 0.31. The rough idea is the same for USI-LS, as the same converters will use and produce their counterparts in TAC-LS. 

### Short Version

Just want to know how to keep your Kerbals alive, read this. If you want more details skip to the sections below.

In order to keep Kerbals alive, you will need
* 1 [[Aeroponics Module|MK II – Life Support#aeroponics]] with 350 [[Machinery|Resources#machinery]]
* 1 [[Kerbitat(tm)|MK II – Life Support#kerbitat]]with 350 [[Machinery|Resources#machinery]]
* for MKS: 1 [[Inflatable Agriculture Module|MK-II-–-Life-Support#inflatable-agricultural-module]] per 2 Kerbals and 1 [[Inflatable Habitation Module|MK-II-–-Life-Support#habitation]] per 2 Kerbals
* for OKS: 1 [[OKS Agricultural Module|MK-II-–-Life-Support#inflatable-agricultural-module]] per 5 Kerbals and 1 [[Habitation Ring|MK-II-–-Life-Support#habitation]] per 10 Kerbals
* An initial amount of [[Food|Resources#food]], [[Oxygen|Resources#oxygen]] and [[Water|Resources#water]]
* 1 [[Colony Control Center (C3)|MK-II-–-Life-Support#pioneer]] with a stack of [[SpareParts|Resources#spareparts]]
* A stack of [[SpareParts|Resources#spareparts]]
* Enough Energy supply to keep the Modules running (a rough estimation is 4 Energy per second and Kerbal)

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
* [[Aeroponics Module|MK II – Life Support#aeroponics]]
* [[Kerbitat(tm)|MK II – Life Support#kerbitat]]

### Resources Flows

There are three recycling circuits for each pair of the needed/produced Resources.

These circuits are self-sustaining. You do not need to add additional resources to keep them going.

### Water

The [[Purify|Aeroponics Module#Purify]] Converter of the Aeroponics Module can convert WasteWater back to Water.

[![Water Circuit](http://i.imgur.com/Ubs5LQp.png)](https://github.com/mhoram-kerbin/USI-Kolonization-Systems-Resources/tree/master/LifeSupport)
### Oxygen

The [[Greenhouse|Aeroponics Module#Greenhouse]] Converter of the Aeroponics Module can convert CarbonDioxide back to Oxygen.

[![Oxygen Circuit](http://i.imgur.com/oav811L.png)](https://github.com/mhoram-kerbin/USI-Kolonization-Systems-Resources/tree/master/LifeSupport)

### Food

The Food Circuit is a little bit more complex than the other two.

It requires both the [[Aeroponics Module|MK II – Life Support#aeroponics]] and [[Kerbitat(tm)|MK II – Life Support#kerbitat]].

The values of this chart are taken from TAC LS v0.9.x, but the used modules are the same.

[![Food Circuit](http://i.imgur.com/wlB2048.png)](https://github.com/mhoram-kerbin/USI-Kolonization-Systems-Resources/tree/master/LifeSupport)

### Additional Resources

While the essential Life-Support-Resources are in a closed circuit, the processing will need additional Resources to function.

* [[PunchCards|Resources#punchcards]]
* [[SpareParts|Resources#spareparts]]
* [[ElectricCharge|Resources#electriccharge]]

### Efficiency

[[Aeroponics Module|MK II – Life Support#aeroponics]] and [[Kerbitat(tm)|MK II – Life Support#kerbitat]] can support an unlimited number of Kerbals based on the number of available
* [[Inflatable Agriculture Modules|MK-II-–-Life-Support#inflatable-agricultural-module]] and [[Inflatable Habitation Modules|MK-II-–-Life-Support#habitation]] for MKS
* [[OKS Agricultural Modules|MK-II-–-Life-Support#inflatable-agricultural-module]] and [[Habitation Rings|MK-II-–-Life-Support#habitation]] for OKS

A rough estimation is that for MKS, a single Inflatable Agriculture Module with a single Inflatable Habitation Module can support 2 Kerbals. For OKS, two Agricultural Modules and a Habitation Ring will support 10 Kerbals.

For MKS you can easily calculate how many Kerbals can be supported. Look at the efficiency of the Kerbitat(tm) and Aeroponics Module (in %), take which one is smaller, divide it by 100% and multiply it by 2. So for each 50%, one Kerbal can be sustained.