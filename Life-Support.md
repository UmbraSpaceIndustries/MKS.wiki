## Life Support in USI Kolonization System (UKS)
This is based on [USI Life Support](http://forum.kerbalspaceprogram.com/threads/116790) version 0.1.5. TAC Life Support is covered below and is not current for KSP 1.0.4.

* [USI Life Support](#usi-ls)
    * [LS Parts](#ls-parts)
    * [UKS Parts](#usi-parts)
    * [Flowchart](#eco)
    * [Resource Flow](#usi-ls-flow)
* [TAC Life Support](#tac-ls)
    * [Short Version](#short)
    * [Long Version](#long)
    * [Resource Flow](#flow)
    * [Food, Water and Oxygen](#food)
        * [The Fast Conversion](#short)
        * [The Slower Conversion](#long)
	    * [Using These Organics](#organics)
    * [Efficiency](#eff)
* [Guidelines](#guidelines)

---
## <a name="usi-ls">USI Life Support for USI Kolonization System (UKS)
USI Life Support is a simplified life support system that relies on four resources to keep your Kerbals alive:
* `ElectricCharge`, a stock resource in the game.
* `Supplies`, or Nutritional Organic Meal Substitute (N.O.M.S.) for your Kerbals.
* `Mulch`, a byproduct of `Supplies` consumption which can be recycled back into `Supplies`.
* `Fertilizer`, used in some early conversion cycles and for more an efficient production. Can only be sourced at KSC and cannot be produced in the field.

`ElectricCharge` is simply the electric charge which is part of the stock game (solar panels, batteries, etc.). Kerbals require 0.01 `ElectricCharge` per second which is very little. A small battery will keep a Kerbal alive for many, many days. 
`Supplies` are provided by USI Life Support containers. Kerbals consume 1.08 `Supplies` per day (0.00005 per second) and produce 1.08 units of `Mulch` per day (0.00005 per second).

Kerbals can go 15 days without `Supplies` without incident. After 15 days, non-exceptional Kerbals (Jeb, Bill, Bob, Valentina - those in orange suits) will simply stop working. They'll stay in their seat but they won't EVA, they won't command the ship - they'll act like tourists. Once provided `Supplies`, they'll return to work. Orange-suited Kerbals consume `Supplies`, but they'll never quit. Additionally, on Kerbin Kerbals will not strike if below 50km altitude. They will still consume resources but will happily keep working. Assume they find some berries to eat if they run out of food. No need to manage `Supplies` for ground bases and most atmospheric craft on Kerbin. 

### <a name="ls-parts">Parts in USI Life Support Install
* Life Support MiniPak (Supplies): 100 `Supplies` (92 Kerbal-days), surface mount
* Life Support MiniPak (Fertilizer): 100 `Fertilizer`, surface mount
* Life Support MiniPak (Mulch): 100 `Mulch`, surface mount
* Life Support Tank (1.25): 500 `Supplies` (462 Kerbal-days), inline mount
* Life Support Tank (2.5): 4,500 `Supplies` (4,166 Kerbal-days), inline mount
* Life Support Tank (3.75): 15,000 `Supplies` (13,888 Kerbal-days), inline mount
* Nom-O-Matic 5000 Greenhouse: Produces `Supplies` using `Mulch` and `ElectricCharge`
* Nom-O-Matic 25000 Greenhouse: Produces `Supplies` using `Mulch`, `Fertilizer` and `ElectricCharge`

### <a name="usi-parts">Parts in USI Kolonization Install
USI Kolonization adds only one additional resource:
* `Organics`, an intermediary stage in the `Mulch` to `Supplies` process, can also be produced in-situ using `Water` and `Substrate`.

And several new converter modules:
* [[MK-V Agricultural Module|MK V – Exploration#MKV_AgModule]]: Produces `Organics` using `Mulch`, `ElectricCharge`, `Fertilizer`, and `Machinery`
* [[MK-V Habitation Module|MK V – Exploration#MKV_HabModule]]: Produces `Supplies` using `Organics`, `ElectricCharge`, and `Machinery`
* [[Pioneer Module (OKS/MKS)|MK II – Life Support#pioneer]]: Produces `Supplies` using `Mulch`, `ElectricCharge` and `Machinery`
* [[Aeroponics Module (OKS/MKS)|MK II – Life Support#aeroponics]]: Produces `Organics` using `Mulch`, `ElectricCharge` and `Machinery`
* [[Kerbitat Module (OKS/MKS)|MK II – Life Support#kerbitat]]: Produces `Supplies` using `Organics`, `ElectricCharge` and `Machinery`

Kolonization modules must be staffed and efficiency bonuses govern total throughput, but not conversion ratios. 

### <a name="eco">Resource Economics
`Supplies` are part of a simple resource loop: `Supplies` -> `Mulch` -> `Organics` -> `Supplies`. `Fertilizer` is used in some loops for greater `Mulch` -> `Organics` efficiency and for early unlock converters. 

Kerbals automatically produce one unit of `Mulch` for each unit of `Supplies` consumed. `Mulch` needs to be stored in a suitable container such as the Pioneer Module, otherwise it's purged as it's produced. `Mulch` can be immediately recycled back to `Supplies` using only `ElectricCharge` in a Nom-O-Matic 5000 Greenhouse Module with a 50% efficiency rate and can process as much `Mulch` as a single Kerbal produces. Nom-O-Matic does not need to be staffed and does not benefit from _workload efficiency_ bonuses. 

![Life Support Production](https://dl.dropboxusercontent.com/u/18795087/KSP/uksWiki/prod_life_support.svg)

### <a name="usi-ls-flow">Resource Flow as of USI-LS 0.1.2 and UKS 0.31.4
In terms of _economic efficiency_, the following recycling economies are possible:
* 50% _economic efficiency_ at converting `Supplies` to `Supplies`. Requires a modest amount of `ElectricCharge` to power greenhouse. Does not require staffing, 1 Nom-O-Matic will convert 1 Kerbal in `Mulch`.
* 50% _economic efficiency_ at converting `Supplies` to `Supplies`. Requires a twice as much `ElectricCharge` as Nom-O-Matic, can scale to support up to 10 Kerbals worth of `Mulch` but _workload efficiencies_ come into play and may be difficult to operate efficiently early on and will require staffing.
* 90% _economic efficiency_ at converting `Supplies` to `Supplies`. Requires nearly 100x as much `ElectricCharge` as Nom-O-Matic, can scale to support dozens of Kerbals worth of `Mulch` but _workload efficiencies_ come into play but can operate with very little staffing later in game. Requires far more R&D and a more complex vessel to achieve.
* 120% _economic efficiency_ at converting `Supplies` to `Supplies` with consumption of `Fertilizer`. `Fertilizer` can only be sourced from KSC and therefore must be shipped to colonies, but can significantly extend resources as 1 unit of `Fertilizer` can convert 20 units of `Supplies` into 24 units of `Supplies`. Be aware that some excess `Supplies` storage space may be needed or careful planning to prevent dumping of `Mulch`. 

A 50% economic efficiency will double the initial supply. 100 units of `Supplies` will produce 50 units after one recycling generation, another 25 after the 2nd, 12.5 after the 3rd. In the end 200 units of `Supplies` can be consumed. At 90% economic efficiency 100 units of `Supplies` will allow 1000 units to be consumed. 

A 200 unit supply of `Fertilizer` can turn 100 units of `Supplies` into 24,000 units of `Supplies` which can then be extended to 240,000 units of `Supplies` with a 90% economic efficiency process.

There is currently no fully closed loop cycle without some form of ongoing resource extraction. Surface access to `Water` and `Substrate` is required for self-sustaining colonies. `Fertilizer` can have a dramatic impact on extending even modest resource amounts if used wisely. 

---
## <a name="tac-ls">TAC Life Support for OKS/MKS:
_This is accurate as of [TAC Life Support (TAC-LS)](http://forum.kerbalspaceprogram.com/threads/40667) version 0.11.1.20_

The information described below is updated to MKS 0.31.6. The rough idea is the same for USI-LS, as the same converters will use and produce their counterparts in TAC-LS.

### <a name="short">Short Version
Just want to know how to keep your Kerbals alive, read this. If you want more details skip to the sections below.

In order to keep Kerbals alive, you will need:
* 1 [[Aeroponics Module|MK II – Life Support#aeroponics]] with 200 `Machinery`
* 1 [[Kerbitat(tm)|MK II – Life Support#kerbitat]] with 200 `Machinery`
* For MKS: 1 [[MK-V Agricultural Module|MK V – Exploration#MKV_AgModule]] per 2 Kerbals and 1 [[MK-V Habitation Module|MK V – Exploration#MKV_HabModule]] per 4 Kerbals
* For OKS: 1 [[OKS Agricultural Module|MK II – Life-Support#agricultural]] per 5 Kerbals and 1 [[OKS Habitation Ring|MK II – Life-Support#habitation]] per 10 Kerbals
* An initial amount of `Food`, `Oxygen` and `Water`
* 1 [[Pioneer Module|MK II – Life-Support#pioneer]] with 200 `Machinery`
* A stack of `Machinery`
* Enough `ElectricCharge` to keep the modules running (approximate: 65 `ElectricCharge`/s and 1 `ElectricCharge`/min per Kerbal)

### <a name="long">Long Version
To survive, Kerbals need each (Kerbin-)Day
* Water (0,242 u)
* Oxygen (37,012 u)
* Food (0,366 u)
* ElectricCharge (306 u)

and they produce each (Kerbin-)Day:
* WasteWater (0,308 u)
* CarbonDioxide (31,971 u)
* Waste (0,033 u)

USI Kolonization Systems provide Converters to extend Life Support.
* [[Pioneer Module|MK II – Life-Support#pioneer]]
* [[Aeroponics Module|MK II – Life Support#aeroponics]]
* [[Kerbitat(tm)|MK II – Life Support#kerbitat]]
* [[Agricultural Module|MK V – Exploration#MKV_AgModule]]
* [[Habitation Module|MK V – Exploration#MKV_HabModule]]

### <a name="flow">Resources Flows
There are three recycling circuits for each pair of the needed/produced resources. These circuits are self-sustaining. You do not need to add additional resources to keep them going.

**NOTE:** The following conversions are only added when TAC Life Support is installed.

### <a name="food">Food, Water and Oxygen
#### <a name="short">The Fast Conversion
The [[Greenhouse|MK II – Life Support#pioneer]] Converter of the Pioneer Module converts `Waste`, `WasteWater` and `CarbonDioxide` back into `Food`, `Water` and `Oxygen`.

**Greenhouse Converter Production** (at 100% workload efficiency):

Resource       | Consumes       | Produces
---------------|----------------|----------
ElectricCharge | 6              |
Waste          | 0,000006157408 |
WasteWater     | 0,00005699074  |
CarbonDioxide  | 0,005920515596 |
Food           |                | 0,000033854166
Water          |                | 0,000022376158
Oxygen         |                | 0,003427075124
Machinery      | 0.000001       |
Recyclables    |                | 0.000001
2000 `Machinery` required for full operation

#### <a name="long">The Slower Conversion
The [[Greenhouse|MK II – Life Support#aeroponics]] Converter of the Aeroponics Module converts `Waste`, `WasteWater` and `CarbonDioxide` into `Organics`.

**Greenhouse Converter Production** (at 100% workload efficiency):

Resource       | Consumes       | Produces
---------------|----------------|----------
ElectricCharge | 12             |
Waste          | 0,000001539352 |
WasteWater     | 0,000014247686 |
CarbonDioxide  | 0,001480128898 |
Organics       |                | 0,000045
Machinery      | 0.000001       |
Recyclables    |                | 0.000001
2000 `Machinery` required for full operation

The same process can be achieved with the [[MK-V Agricultural Module|MK-V – Exploration#MKV_AgModule]] but with higher consumption/production.

**Greenhouse Converter Production** (at 100% workload efficiency):

Resource       | Consumes       | Produces
---------------|----------------|----------
ElectricCharge | 12             |
Waste          | 0,000003078704 |
WasteWater     | 0,00002849537  |
CarbonDioxide  | 0,002960257798 |
Organics       |                | 0,000075
Machinery      | 0.000001       |
Recyclables    |                | 0.000001
2000 `Machinery` required for full operation

Using `Fertilizer` produces more `Organics` with the same amount as you would use with the Greenhouse Converter of the Aeroponics Module.

**Agroponics Converter Production** (at 100% workload efficiency):

Resource       | Consumes       | Produces
---------------|----------------|----------
ElectricCharge | 12             |
Waste          | 0,000001539352 |
WasteWater     | 0,000014247686 |
CarbonDioxide  | 0,001480128898 |
Fertilizer     | 0,0000025      |
Organics       |                | 0,0000525
Machinery      | 0.000001       |
Recyclables    |                | 0.000001
2000 `Machinery` required for full operation

#### <a name="organics">Using These Organics
The [[Habitat|MK II – Life Support#kerbitat]] Converter of the Kerbitat(tm) converts `Organics` into `Food`, `Water` and `Oxygen`.

The same process can be achieved with the [[MK-V Habitation Module|MK V – Exploration#MKV_HabModule]].

**Habitat Converter Production** (at 100% workload efficiency):

Resource       | Consumes       | Produces
---------------|----------------|----------
ElectricCharge | 6              |
Organics       | 0,0001         |
Food           |                | 0,000033854166
Water          |                | 0,000022376158
Oxygen         |                | 0,003427075124
Machinery      | 0.000001       |
Recyclables    |                | 0.000001
2000 `Machinery` required for full operation

### <a name="eff">Efficiency
The [[Aeroponics Module|MK II – Life Support#aeroponics]] and [[Kerbitat(tm)|MK II – Life Support#kerbitat]] can support an unlimited number of Kerbals based on the number of available:
* [[MK-V Agricultural Modules|MK-V – Exploration#MKV_AgModule]] and [[MK-V Habitation Modules|MK-V – Exploration#MKV_HabModule]] for MKS
* [[OKS Agricultural Modules|MK-II-–-Life-Support#agricultural]] and [[OKS Habitation Rings|MK-II – Life-Support#habitation]] for OKS

A rough estimation is that for MKS, two MK-V Agriculture Modules with a single MK-V Habitation Module can support 2 Kerbals. For OKS, two Agricultural Modules and a Habitation Ring will support 10 Kerbals.

# <a name="guidelines"> Guidelines
[Roverdude](http://forum.kerbalspaceprogram.com/threads/79588-1-0-4-USI-Kolonization-Systems-%28MKS-OKS%29-%280-31-6%29-2015-07-29?p=2120950&viewfull=1#post2120950):
On land bases, with water and substrate drills, Cultivator is best (free organics from renewable harvestables).

For extending supplies on an orbital station, Agroponics is best. Always. It's mass neutral. (1 ton of waste/fertilizer stuff becomes 1 ton of organics). If the fertilizer runs out, you can use the greenhouse in a pinch.

Greenhouse + Cultivator is fine because there is no input overlap. Greenhouse + Agroponics is bad because the greenhouse is lossy wrt waste. 