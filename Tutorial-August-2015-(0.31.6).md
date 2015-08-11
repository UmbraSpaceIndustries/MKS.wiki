(WIP - Note1: avoid editing this page or you may lose your changes. Until I review this page AND get my own launch I'm going make massive edits in a separate editor and dump the contents in here.)

# Goals
Get a TAC-LS base that is self sufficient and can be used to produce new ships.

Minimize the number of launches/payload size, if possible to a single launch.

## Approach
The approach is the following: sending an initial pioneer module to the mun, and after that they'll rely on rocket parts shipments to build themselves whatever they need until they have a full blown auto sufficient base.

Since I'm not a veteran I'm not sure how things will turn out, that's why I'm sending 1 year worth of food in the first ship - plus whatever I get from greenhouses etc. My personal goal is test the approach on the Mun, and if that works I'll repeat it in my first Duna window. It better work because those kerbals won't get any rescue ship anytime soon.

That's why it's important to know how many rocket parts I need to send so I can achieve that, because that armada is going into the same launch window in 34 Kerbin days.

The first launch has a container with 4000 rocket parts. Let's see how far we can go with that alone!

Pinky Hacking Shack, a subsidiary of Brain Industries, selected the best engineers and kerbonauts for this mission. Don't let them down!
## Requirements:
* MKS mod 0.31.6
* EPL mod 5.2.2. Refer to the MKS FAQ for how to install EPL.
* KAS KIS  mod (0.5.4/1.2.1)
* 1 Engineer and 1 Scientist (at least 1 star each)
* Knowing how to launch, enter another SOI and land things with a sky crane/chutes or equivalent design.
 1. It's probably very usefull to be able to land vessels close to another. About 2000m is probably ok (insert expert advice: what is the recycling range?)
* Being able to scan the planetary body of interest for resources
* Be patient and try not to go over long trips on the first try, I'm sure this is complex enough that you or I will skip something important.
  1. Hey, why not strap some wheels and try this on KSC countryside to get a feeling of it first?

Although I'll give instructions for how to build your disconnected base, I will abstract from whether your parts are connected or disconnected. It is up to you to troubleshoot those problems. When in doubt, connect them.

What won't be covered here: Orbital building, how to perform KAS/KIS connections, EPL mechanics, EPL install (refer to the specific MKS instructions for installin EPS), scanning for resources, orbital mechanics to get you near other bodies, launching/landing methods. You'll probably need all of that at some point, but right now: Focus focus focus!

You can still have fun reading and discover all the specific MKS functionalities by reading this tutorial. And that knowledge can be used to do things your way.

### Suggested mods:

* ScanSat: if you find stock scanning too easy/OP you can try it. However I advise against using it if you're not already used to having it. Focus focus focus.
 1. another advantage of ScanSat is using those big maps for finding a nicer spot. But that's really up to you.
* USI-LS or another Life Support mod. You'll probably want to skip any life support mods if you're not already used to them. There's plenty of information to absorb in here.
 1. It can really be critical to install Smart Parts if you choose to use TAC-LS. It has a fuel valve that can be used to dump excess resources, it can be handy if your converters stop getting you food because there's no more room for converting water/oxygen. Don't worry you won't need it from the start.
* ObiVanDamme workshop. It's like EPL for single parts (up to 2000L). Handy for printing whatever you asked Jeb to pack but he wasn't listening.
 1. Don't worry, you can eventually build a single part vessel with EPL.
* If you don't like stock fuel refining you can try Karbonite or Biomass.

This guide will use TAC-LS 0.11.1.20, but other users may find it usefull as well.

# Pre-launching phase
* The ramp-up of your base will be strongly correlated with the amount of resources you can get within a (2000m radius? insert expert advice here).
 1. IMHO the priority is: Water, Substrate, Minerals/MetalOre, Ore, Uranite. Your mileage may vary ;)
 1. Advice: you may try to land close to a biome boundary, so you have more chances to get everything
* Life Support Mods
 1. TAC-LS: You'll need an already identified landing spot that contains at least 2.5% water for the initial landing. It's very important to get a decent amount of substrate as well, but that's not that critical right now.
 2. if you're --stupid-- brave enough you can start scanning after you get there
 1. USI-LS: ?
 * I'll assume that you already have ample access to fuel on the chosen SOI, either by ISRU or by shipping them in. It'd be noted if/when it's needed. As a guideline, it's nice to have an extra ship that can mine for local fuel availability.

 ---- Get a separate page here
(Insert craft file link here)
# VAB Shipbuilding 1 a.k.a. Base Node Pioneer - Parts list:
* MKII
  1. Pioneer module + base with legs
  1. remember to fill it with 2000 machinery, you'll probable make good use of it
  1. fill it with organics to the top. Because.
  1. (optional) include a 3.5 container with 4000 Rocket Parts to be landed close to the pioneer module. Or send them in a separate vessel.
* MKV
  1. Power pack
  1. sifter
  1. soil sampler
  1. Supply Redi Pak for Enriched Uranium (be careful to avoid displacing too much your center of mass. A small 100U may be more than enough)
* KAS/KIS (added to the MKII base module inventory)
  1. (optional) 6 CC2 connector ports
  1. 2+ screwdrivers. They're always missing when you most need them.
  1. (optional) and some explosives (you never know when they come in handy)
  1. (optional) bring in a GhettoBlaster for some extra fun :) Those kerbals earned it!
* EPL
  1. 2 mallets (in case you lose one)
  1. 10 survey stakes
* TAC-LS:
  1. A supplies container enough for until you enter the new SOI and land. Take that number and put on a 20% margin, then find a can that can hold at least that.
  1. a water splitter,
  1. an exclusive food container enough for an extra Kerbin year (422 days) on top of the previous supplies. Ideally enough for waiting for a rescue missin to launch and arrive.
  1. the smallest hex can of waste you can find
* USI-LS
  1. (insert expert advice here)

## Now the why's (a.k.a. the specs). Skip to [[Launch|From launch to beyond Kerbin]] section to get started:

### Spot:
* If you're lucky enough as [BrutalRIP](http://forum.kerbalspaceprogram.com/threads/79588-1-0-4-USI-Kolonization-Systems-%28MKS-OKS%29-%280-31-6%29-2015-07-29?p=2041511&viewfull=1#post2041511) to find all resources in one place just go there and be happy. Now if you're more like a normal kerbal, aim now for a decent amount of water AND substrate while trying to maximizing other resources (specially MetalOre, Minerals).
* If it's not possible to get both, I'd choose water.
 1. TAC-LS: you definitely need water in your first spot, or you may fail miserably faster than you think. The only option here is  packing 1 year worth of water and oxygen.
* Refer to Stock Scanning/Scan Sat docs if you want to know how to find a nice spot.
* The parts list includes a MKV-Soil Sample System just in case. I'm not sure how to use it yet but I bet it will come in handy.

### Crew:
* 1 Engineer to get the initial modules connected with KAS/KIS
* 1 Scientist so you can use the sifter (essential if you're following the TAC-LS instructions, but also important later on)
* The less stupid they are the better: the faster they'll build new ships with the EPL
* The more stars they have the more productive they get in MKS. Get at least one star for each.

### TAC-LS:
* Water, Oxygen: The plan is to have only enough oxygen, water for the trip. Plan accordingly to your destination.
* The sifter: as soon as you land, mine for water using the sifter, and use the water splitter to get oxygen. DO NOT turn the splitter until you start mining for water, or your kerbals will die out of water.
* Food: however the food will need to last you until you get a full blown base, because that's the last thing I'll care about.
* Waste hex can: I picked the smallest waste can so you can benefit from the pioneer recycling. Not that I'm counting on it but it may come in handy. I'll use them only in case some contingency plan arises. BTW I like the idea to max out the waste, waste water, CO2 so I have plenty of for recycling, just in case.
* Power pack, because my kerbals will die without electricity for an extended time (was it 1h? not sure). Make sure you have an adequate continuous power source if you're going into a far away place, because those things run out of fuel eventually. And no, you cannot refuel them.

### Non-TAC-LS:
* Bring enough supplies/snacks/whatever you need so that you can last for the trip AND at least 1/2 year after landing. I'll let the planning for you.
* I suggest a MKV power pack, but in some cases solar panels+batteries may be adequate as well. (expert advice please review!)

### Other mods:
* MK-II pioneer module:
  1. It contains an EPL survey station, and this will convert rocket parts into new base modules.
  1. You can replace the modular base for stock legs if you want, just remember to include the screwdriver, mallet etc somewhere else.
  1. Including flexotubes may make it easier when you need to connect newer modules.
* Enriched Uranium
  1. A small amount can feed a reactor for a long time, while mining and sending it through a centrifugue in the new base can be very expensive at first.
* EPL:
  1. If you don't install it you can't build new modules in place, which is central to this tutorial. However you can always send new vessels from Kerbin, so not all is lost.
  1. Mallets and stakes are needed for choosing the location of newly produced modules (you can review EPL docs for more info later on, don't worry about it now).
* KAS/KIS:
  1. although MKS allows for disconnected bases, the first modules will probably need to be connected for your convenience. Anyway you'll need that for placing the EPL stakes in the ground.
  1. there will probably arise some case where you need to transfer resources from an incoming/to outcoming ship, use CC2 connectors for that

Feel free to replace parts if you're confident you can find something equivalent.

---- Get a separate page here

# From launch to the first settlement

## On the launchpad
* Right click the pioneer module, and make sure the "Vessel productivity" is greater than 0 (any number above 0.5 should be fine). If not, pick some less stupid kerbals, because these guys won't be able to build any single ship.
 1. Ignore this info if you didn't install EPL and will send new vessels whenever you want to expand your base, instead of building them on site.

## In orbit and later
* Power Pack facts:
 1. Right click on your Power Pack and turn it on!
 1. It needs at least 1 crew on the same vessel for it to work. And when that's an engineer you get wireless transmission for nearby MKS converters (I wonder if they contain Tesla Coils?)
 1. when producing at 100% efficiency you'll get (insert nominal EC here), plenty for a modest sized base.
 1. its plutonium has a half life of (???) and cannot be neither refueled nor turned off. At least there's no good in it, you won't save any plutonium by doing that, same as on any RL RTG.
 1. it has an exponential decay as happens with any radioactive source. It means that for each period of (insert half life here) the EC will drop by half the previous period. Plan your travel times accordingly.
* Pioneer facts:
 1. Greenhouse (Life support only): See your supplies level falling for a couple of days, then try turning on the Greenhouse. You should notice how those levels fall slower, or if you're lucky enough, start rising again.
 1. A single greenhouse at 100% can provide enough resources for 2 kerbals, provided they have enough of the input resources and the maximum amount of machinery(2000) on the module.
 1. Embedded Science Lab: it also contains a science station akin to the MPL lab, capable of holding up to 500? data and 500? science. Run any experiments that you have on board, like the Crew Report. Even if you already did that experiment, you should be presented with the option of processing it on your vessel using your scientist. Now, right click the pioneer module and hit 'start research'
 2. this is actually a stock function included in the Pioneer module, refer to stock docs for more info (MPL thread link here?)

Effectiveness will impact how fast your greenhouse will work. If you get 200% it means you'll produce enough for feeding 4 kerbals. On the other hand, if you don't have enough machinery it will work proportionally slower. Refer to the (insert link to Effectiveness) for a thorough information on it.

## After Landing:
Land on your chosen spot, and start having fun
* MKS facts: you can EVA an engineer and whenever you get close to a particular part (about 5m?), right click on it.
 1. You should see a button for scraping, that will allow you to turn that part into recyclables at a 75% loss ratio. You can also ??? and convert them into specialized parts, which is a special resource that can't be produced outside KSC. More detail on those later.
 1. The Pioneer can hold up to 2000 recyclables, and will collect them whenever you scrap any nearby parts. Just don't go over the top of your capacity right now, or you'll end up losing those very usefull parts.
 1. A single 3.5m Rhino rocket engine will yield about 2000 Recyclables when scraped! And it'll take you a long time to get to that level on your initial base, so try and avoid losing those precious resources, they'll really allow you to quickstart your industries
* Soil sampler facts:
 1. (insert expert advice here)
* Sifter facts:
 1. This is the simplest way of mining on another body: it's a shovel!
 1. It can get you water, substrate, minerals and metallic ore to get your base started! Just be careful to get a spot with at least 2.5% concentration, and make sure to have enough storage for it
 1. You need a scientist to operate a sifter.
 1. (expert advice on flow: I know I don't need to put containers side by side with the sifter, can someone offer a nicer explanation here?)
* TAC-LS important info:
 1. turn on the water sifter. If you can't get water out of it go choose another spot immediately. Turn on the Soil Sample System and check the map, maybe you can find a slightly better spot close to you.
 1. TAC-LS only: after you have a steady income of water, turn on the water splitter. Check that you can produce more water than you spend it, or else you're gonna have thirsty/breathing problems.
* Insert USI-LS instructions here

Congratulations! Your base is set, and ready to get bigger!

---- cut page here ?
## Phase 2
Congratulations! As soon as the first rocket parts shipment arrives you can produce your first module. You can get through this phase for aprox. 3000 Rocket parts if you're savy enough.

Get yourself a Fabrication module with a smelter strapped on it, as well as a MKV workshop and a container for Recyclables/Rocket Parts/Machinery and another for Chemicals/Polymers/Metals. You're probably going to want to build it with included Flexotubes for connecting them with your pioneer module.

I suggest you have room for at least 4000 Rocket Parts. That's about a good number for building a lot of the initial things, and I'm not sure whether EPL lets you start building if you don't have the total amount needed.

When they're ready you can start scraping any parts you don't need and use the fabricator function "recycling" to transform them into chemicals/polymers/metals. Then use the smelter to produce Rocket Parts out of them. Just don't recycle any Rocket Parts containers yet, you may need them soon to hold more and more Rocket parts.

Remember to connect the Fabricator directly to the Pioneer module so you get the EPL bonus when building new ships. Use your preferred method, mine is flexotubes for more robust connections, and KAS CC2 connectors when that doesn't work out (did you remember to include those in the pioneer base?). Anyway, you need some way of transferring those rocket parts from the fabricator to the Pioneer.

## Phase 3
If your energy source is running out/inadequate it may be a good idea to make your first PDU right now. If not, skip to phase 4 and get back here later. Consider building some solar panels if you're on a stretch but have enough EC for spending the whole night alive.

If you decided to build your PID right now, you'll need a modest amount of Rocket Parts (less than 2000 for a PDU + MKII base?).

Once that's ready it's time to use that Enriched uranium that you shipped from the initial Kerbin Launch. Get your Enginner in EVA, get close to the PDU and right click on it. Click Maintenance and the Enriched uranium should be transferred to it. Transfer also some amount of machinery so it will get above 0% productivity. Any small amount will be sufficient right now to power your small base.

Take your engineer inside the PDU and power it up. Have a look on the available EC, if it's going down you may need more machinery. It's nice to know that whenever you have an Engineer inside a vessel that either has a PDU or a power pack you can transmit EC wirelessly up to a ? m range.


## Phase 4
Now that you have a fabrication module, a smelter and a long term power source on your base, start drilling everywhere to get MetalOre, Substrate,Minerals and get that base going. After getting a steady supply of those items you must have at least 4000U worth of rocket parts before going to the next phase.

If you can find any of these right where you are in a concentration above 2.5% you can mine them with your shovel. Consider mining in your local terrain even if concentration is low. You'll save on fuel/time/tanks and best of all, you won't lose your focus. The MKS big drills can mine for resource if at least a ?? concentration is available.


If not the only option may be to build a drone mining ship. Put in at least one drill of the appropriate type (carefull, each will cost you about 1000 Rocket Parts) and an appropriate container. Do it using rocket engines, wheels, whatever you need, but you absolutely need to get at least a small amount (2000U?) of each of those resources right now.

This can be a very hard or very easy phase, depending on your luck and proficiency. And estimating how many Rocket Parts you should have available BEFORE starting this phase is very hard to estimate.

If you use any life support mod watch those resources closely, it's always easier to plan ahead of time than later, so you can pull in some tricks in time. Consider scrapping any non-essential ship if an emergency arises.

## Phase 5
Now you can pratically claim auto suficiency! In case you use any life support mod you still should have some decent amount of supplies left. Hang on, we'll solve that problem soon.

Build a refinery! Did you know that the smelter throws away aprox. 90% of the resources inputted? You'll notice a big difference on the speed you can get rocket parts. Transfer some amount of machinery into them so they go above 0% efficiency. Turn on all its converters and off the smelter's.

It may be a nice time to build more machinery, you should still be counting on the initial amount of 2000 otherwise.

## Phase 6
* Build some MKII Kerbitats, Aeroponics modules to get started with food production. Transfer some amount of machinery into them so they go above 0% efficiency.
 1. you need only one MKII kerbitat and Aeroponics to supply an unlimited amount of Kerbals
 1. you need at least one MKV agricultural and Habitation module, but each one you add will improve your efficiency proportionally
 1. Use only the converters in the MKII modules, they're more efficient than their MKV equivalents
 1. If you have 2 Kerbals you'll need the MKII converters running at 100% to get even. If there are 4 Kerbals you'll need 200%, etc.
 1. To improve your efficiency you can try raising happiness, available workspaces; putting more machinery into those modules; bring more kerbals into those modules; or getting an akademy to train your kerbals and get them more stars

* TAC-LS only: Remember your water needs may be covered from the start, and you get oxygen out of water and bring in new Kerbals. So the only thing you really need here is food.
 1. Watch out for max oxygen,water levels, because when they're full your habitat converter will stop working. Use the valve from Smart Parts mod to dump excess resources in an emergency (they can be installed with the screwdriver, refer to KIS docs).

## Phase 7
The only thing possibly missing on your base is a source of enriched uranium. Drill for uranite, build a fuel refinery and let it pass through the centrifuge. You already know how to replenish those, right?

## Phase 8
Profit! How about you get started again from Phase 1, this time you can launch from your new base.

The only drawback is that you can't build power packs in situ. Consider sending some solar panels along with fuel cells instead.
