This article covers Life Support for v0.21.1 with [TAC Life Support v0.10](http://forum.kerbalspaceprogram.com/threads/40667-0-24-2-TAC-Life-Support-v0-10-29).

# Short Version

Just want to know how to keep your Kerbals alive, read this. If you want more details skip to the sections below.

In order to keep Kerbals alive, you will need
* 1 [[Aeroponics Module|Aeroponics Module]]
* 1 [[Kerbitat(tm)|Kerbitat(tm)]]
* for MKS: 1 [[Inflatable Agriculture Module|Inflatable Agriculture Module]] per 2 Kerbals and 1 [[Inflatable Habitation Module|Inflatable Habitation Module]] per 2 Kerbals
* for OKS: 1 [[OKS Agricultural Module|OKS Agricultural Module]] per 5 Kerbals and 1 [[Habitation Ring|Habitation Ring]] per 10 Kerbals
* An initial amount of [[Food|Resources#food]], [[Oxygen|Resources#oxygen]] and [[Water|Resources#water]]
* 1 [[Colony Control Center (C3)|Colony Control Center (C3)]] with a stack of [[ReplacementParts|Resources#replacementparts]]
* A stack of [[PatchKits|Resources#patchkits]] and [[RepairKits|Resources#repairkits]]
* Enough Energysupply to keep the Modules running (a rough estimation is 4 Energy per second and Kerbal)

In such a setup do not switch on the Air Filter, since this will drain your Oxygen suppy.

# Long Version

## Overview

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

## Resources Flows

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

## Additional Resources

While the essential Life-Support-Resources are in a closed circuit, the processing will need additional Resources to function.

* [[PunchCards|Resources#punchcards]]
* [[PatchKits|Resources#patchkits]]
* [[RepairKits|Resources#repairkits]]
* Energy

## Efficiency

[[Aeroponics Module|Aeroponics Module]] and [[Kerbitat(tm)|Kerbitat(tm)]] can support an unlimited number of Kerbals based on the number of available
* [[Inflatable Agriculture Modules|Inflatable Agriculture Module]] and [[Inflatable Habitation Modules|Inflatable Habitation Module]] for MKS
* [[OKS Agricultural Modules|OKS Agricultural Module]] and [[Habitation Rings|Habitation Ring]] for OKS

A rough estimation is that a sinlge Inflatable Agriculture Module can support 2, an Inflatable Habitation Module 2, an OKS Agricultural Module 5 and a Habitation Ring 10 Kerbals.

For MKS you can easily calculate how many Kerbals can be supported. Look at the efficiency of the Kerbitat(tm) and Aeroponics Module (in %), take which one is smaller, divide it by 100% and multiply it by 2. So for each 50%, one Kerbal can be sustained.
