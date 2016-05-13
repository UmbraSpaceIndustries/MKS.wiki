# This page is currently outdated and is only kept for legacy support.

### Logistics Hub
A logistics hub with accompanying automated delivery drones that can shuttle resources between ships, both in the SOI of the planet you are on and on the surface. Requires fuel to shuttle resources.

#### Basic Parameters
* Mass (dry): 15 t
* Crew capacity: 0
* Cost (dry): 4000 &#x20ad;
* Category: [[MKS Tier 2 (Manufacturing)|MKS Tier 2 (Manufacturing)]]
* Tech required: advConstruction

#### Usage

The Logistics Hub is used to send resources within a SOI. This can be to or from the vessel/base with the hub, or between any two vessels in that SOI. The transfer fuel will always be deducted from the vessel attached to the hub, so it is typically a good idea to have it connected to a large fuel supply or a mining setup (Drilling or skimming work great) It takes about 7 hours to transfer from surface to orbit, and about an hour for orbit to orbit. Exact times are dependent on the distance and gravity well. The fuel cost is also affected by the difference in inclination, and gravity wells and is then multiplied by transfer mass.  

A check for completed deliveries occurs when the vessel with the Hub is focused, and every 60 seconds after that.  If you see a delivery go negative, wait until at least -60s before asking for help.  Also, **if the destination changes orbit too greatly, about 10%, the transfer will fail.**

You can find a detailed tutorial at the end of [Tutorial 02- Orbital Logistics](https://github.com/BobPalmer/MKS/wiki/Tutorial-02-Jan-15#4-using-these-resources---orbital-logistics).

#### Limitations

The Logistics Hub is not able to start or finish a transfer to hyperbolic orbits, orbits with very high eccentricity or when it is between two planes that are too different. For best results use circular equatorial orbits.

The hub cannot initiate transfers when it is actively on the launchpad, and has to be wheeled off for that to be done while at the KSC.  The source or destination should also be wheeled off the launchpad/runway before initiating transfers.

[Karborundum](http://forum.kerbalspaceprogram.com/threads/93054) [can not be transferred](http://forum.kerbalspaceprogram.com/threads/79588-0-24-2-USI-Kolonization-Systems-%28MKS-OKS%29-%280-20-9%29-2014-09-12?p=1423228&viewfull=1#post1423228).
