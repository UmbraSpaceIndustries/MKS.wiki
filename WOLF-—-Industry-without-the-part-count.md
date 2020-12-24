Coming Soon:
* WOLF From Scratch: A Walkthrough
  * WOLF Biomes
  * WOLF Modules
  * KSC Biome: Depot
  * KSC Biome: Fabrication Module for Material Kits
  * KSC Biome: Transport Module for Transport Credits
* Intermediate WOLF
  * Multiple Biomes: Kerbin Grasslands, Kerbin Orbit, Minmus Orbit, Minmus Greater Flats (I haven't tested any of this yet so I have no idea what I'm doing here)
  * Transport Routes
  * Combining WOLF with MKS
    * WOLF Material Kits + MKS Specialized Parts on Kerbin
    * WOLF, MKS and Stock fuel plant on Minmus
* How I Learned to Stop Worrying and Love Transport Credits
  * Sample vehicles (PackRat, SSTO spaceplane, NTR interplanetary freighter)
  * Strategies for optimising routes
    * Surface-to-Surface
    * Surface-to-Orbit
    * Orbit-to-Surface
    * Orbit-to-Orbit

The in-game goals for the walkthrough are roughly:

1. Small WOLF depot at KSC to produce Material Kits
1. Build a shipyard in Kerbin Orbit to assemble ships from DIY kits
1. Export (WOLF-stuff) from KSC to Kerbin Orbit
2. Build an industrial base on Minmus, contrasting WOLF infrastructure vs MKS equivalents
2. Export fuel & parts from Minmus to Minmus orbit and Kerbin orbit
1. Build a shipyard in Minmus Orbit (or possibly move the Kerbin shipyard to Minmus)
3. Build a Duna mission in Minmus orbit
4. Establish a new base on Ike & Duna, starting with WOLF infrastructure

I'll be attempting to show how WOLF compares to MKS for certain tasks. The walkthrough will probably take a few hundred hours to write, so watch for a trickle of content over the next few months. I expect to spend up to two hours a day on this.

# WOLF From Scratch

WOLF is an industry-focused extension to the industrial activities enabled in the Modular Kolonisation System. In typical mid- to late-game save files using MKS, you will have hundreds of MKS modules scattered about the place, with your planetary maps littered with various mining, refining or manufacturing facilities.  All of these facilities and the per-tick or per-second calculations they require place significant load on the KSP simulation, and loading up the models when they get in physics range can produce significant lag in the graphics engine.

The idea with WOLF is to provide the same industrial capability as MKS without the part count, without the lag, and without endless futzing around with manufacturing lines to get everything working the way you expect it to.

WOLF is intended as an enhancement to MKS industry — even if you haven't reached the limits of part count for your save game, WOLF can still be handy for you with resource transfers between biomes on the same planet, between surface and orbit, and between worlds.

This guide assumes you have at least used MKS and built a production chain involving resources collected into and retrieved from Planetary Logistics.

## WOLF Biomes

The foundation of industry in WOLF is the "WOLF Biome" and its associated depot. The basic idea is that you dedicate a "WOLF Biome" to certain types of activity, and either transfer resources to other biome depots for further processing, or extract resources through WOLF "Hoppers" for use in the MKS industry that you're familiar with.

You can imagine WOLF Biomes as stuff that happens "behind the scenes" in the KSP world. You build up the industrial machinery to produce the goods that you need, hand that assembled factory to WOLF, then WOLF stops rendering those parts. The entire production line becomes an abstraction, with hundreds of parts abstracted away to a handful of numbers.

Where the world of MKS is concerned with resource concentrations, extractor efficiency, engineer multipliers and storage capacity, the world of WOLF is concerned with resource availability, expressed as one single number. Each WOLF biome has a certain availability for each resource. There are no concentrations to worry about, nor are there survey maps to ponder and prime locations to target for resource extraction. There's just a number for each resource in each biome.

Let's have a look at how this works. First, build yourself a survey rover. You'll need the Surface Scanning Module from the stock game. Here's my Packrat rover with RTGs providing power, the WOLF Transport Computer which we'll discuss later, and the Bon Voyage Autopilot module which I highly recommend (but more about that later).

You'll see the usual resource details in the Surface Scanning Module's window. For each resource there's a concentration tagged "[Surf]" (because it's a resource on the surface) which is then combined with harvester efficiency to determine how much of that resource you'll be extracting per second. You'll also notice the new button in that windows, "Survey WOLF Biome."