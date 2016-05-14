# (This page was a work in progress, and is now very outdated)


Pinky Hacking Shack, a subsidiary of Brain Industries, selected the best engineers and scientists for this mission. Lizliana and Samlin Kerbin, a young kerbonaut couple, will be manning the inaugural flight. Don't let them down, and help their marriage prosper!

# Mission Planning
## Goals
Get a base that is self sufficient on life support and can be used to independently produce new ships.

Minimize the number of launches/payload size, if possible to a single launch.

## Approach
The approach is the following: sending an initial pioneer module to the mun, and after that they'll rely on rocket parts shipments/recycling to build themselves whatever they need until they can mine everything by themselves.

It's easy to find out necessary things for such a campaign, but it can be very tricky to determine what's enough since your mileage WILL vary depending on what resources you find where.

The first launch has a container with 4000 rocket parts. Let's see how far we can go with that alone! You're free to use less or more according to your own goals and style.

Any spare parts like spent fuel tanks and rocket engines will be very helpfull in the long run, so plan to land all your garbage next to your base.

Below you will find technical details. If you get bored by that jump to the [mission start](#launch)
## Requirements:
* MKS mod 0.31.6
* EPL mod 5.2.2. Refer to the [Home](https://github.com/BobPalmer/MKS/wiki#epl) for the MKS way of installing EPL
* KAS KIS  mod (0.5.4/1.2.1)
* 1 Engineer and 1 Scientist (at least 1 star each)
* Knowing how to launch, enter another SOI and land things with a sky crane/chutes or equivalent design.
 1. It's probably very usefull to be able to land vessels close to another. About 2000m is probably ok (insert expert advice: what is the recycling range?)
* Being able to scan the planetary body of interest for resources
* Be patient and try not to go over long trips on the first try, I'm sure this is complex enough that you or I will skip something important.
  1. Hey, why not strap some wheels and try this on KSC countryside to get a feeling of it first?

Although I'll give instructions for how to build your disconnected base, I will abstract from whether your parts are connected or disconnected. I'll give hints on how to do it throughout the tutorials, but it is up to you to decide it. When in doubt, connect them. If there's too much things connected, disconnect them before the Kraken eats your base.

What won't be covered here: Orbital building, how to perform KAS/KIS connections, EPL mechanics, EPL install (refer to the specific MKS instructions for installin EPS), scanning for resources, orbital mechanics to get you near other bodies, launching/landing methods. You'll probably need all of that at some point, but right now: Focus focus focus!

You can still have fun reading and discovering all the specific MKS functionalities by reading this tutorial. And that later that knowledge can be used to do things your way.

### Suggested mods:

* ScanSat: if you find stock scanning too easy/OP you can try it. However I advise against installing it for this tutorial if you're not already used to having it. Focus focus focus.
 1. another advantage of ScanSat is using those big maps for finding a nicer spot. But that's really up to you.
* USI-LS or another Life Support mod. You'll probably want to skip any life support mods if you're not already used to them. There's plenty of information to absorb in here.
 1. It can really be critical to install [Smart Parts](http://forum.kerbalspaceprogram.com/threads/64227) if you choose to use TAC-LS. It has a fuel valve that can be used to dump excess resources, it can be handy if your converters stop getting you food because there's no more room for converting water/oxygen. Don't worry you won't need it from the start.
* [ObiVanDamme workshop](http://forum.kerbalspaceprogram.com/threads/108234). It's like EPL for single parts (up to 2000 liters). Handy for printing whatever you asked Jeb to pack but he wasn't listening.
 1. Don't worry, you can eventually build a single part vessel with EPL.
* If you don't like stock fuel refining you can try Karbonite or Biomass.
* Try [DeepFreeze](http://forum.kerbalspaceprogram.com/threads/124720-1-0-2-DeepFreeze-Continued-%28v0-15-0-5%29-8th-June-2015) to put your kerbonauts to sleep and save tons on supplies. Pack extra batteries!


This guide will use TAC-LS 0.11.1.20, but other users may find it usefull as well.

# Roadmap
![Tutorial Roadmap](http://i.imgur.com/vioBy3j.png)

# Pre-launching phase
* The ramp-up of your base will be strongly correlated with the amount of resources you can get within a (2000m radius? insert expert advice here).
 1. IMHO the priority is: Water, Substrate, Minerals/MetalOre, Ore, Uranite. Your mileage may vary ;)
 1. Advice: you may try to land close to a biome boundary, so you have more chances to get everything
* Life Support Mods
 1. TAC-LS: You'll need an already identified landing spot that contains at least 2.5% water for the initial landing. It's very important to get a decent amount of substrate as well, but that's not that critical right now.
 2. if you're --stupid-- brave enough you can start scanning after you get there
 1. USI-LS: (insert recommendations here)
 * I'll assume that you already have ample access to fuel on the chosen SOI, either by ISRU or by shipping them in. It'd be noted if/when it's needed. As a guideline, it's nice to have an extra ship that can mine for local fuel availability.

# Building

## In the VAB: Parts list
* MKII
  1. Pioneer module + base with legs
  1. remember to fill it with 2000 machinery, you'll probable make good use of it
  1. fill it with organics to the top. Because.
  1. (optional) include a 3.5 container with 4000 Rocket Parts to be landed close to the pioneer module. Or send them in a separate vessel.
  1. (optional) if you have enough room/spare dV fill both the pioneer module and base with legs with recyclables. Just don't top them, let a small room like 10 U. Some converters will really need that space in order for them to work.
* MKV
  1. Power pack
  1. sifter
  1. soil sampler
  1. Supply Redi Pak for Enriched Uranium (be careful to avoid displacing too much your center of mass. A small 100U may be more than enough)
  1. (optional) an inflatable MKS habitat
  1. (optional) a Redi Pack full of fertilizer
* KAS/KIS (added to the MKII base module inventory)
  1. at least 2 screwdrivers. They're always missing when you most need them.
  1. 6+ CC2 connector ports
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
* Stock
  1. a ladder to get in/out of your module (an alternative is a MKV Airlock placed close to the ground)


## Now the why's (a.k.a. the specs). Skip to [Phase 1](#launch) section to get started:

### Crew:
* 1 Engineer to get the initial modules connected with KAS/KIS
* 1 Scientist so you can use the sifter (essential if you're following the TAC-LS instructions, but also important later on)
* The less stupid they are the better: the faster they'll build new ships with the EPL
* The more stars they have the more productive they get in MKS. Get at least one star for each.

### TAC-LS:
* Water, Oxygen: The plan is to have only enough oxygen, water for the trip. Plan accordingly to your destination.
* The sifter and water splitter: as soon as you land you're going to mine for water and get oxygen by doing electrolysis.
* Food: however the food will need to last you until you get a full blown base, because that's the last thing I'll care about.
* Waste hex can: I picked the smallest waste can so you can benefit from the pioneer recycling. Not that I'm counting on it but it may come in handy. I'll use them only in case some contingency plan arises. BTW I like the idea to max out the waste, waste water, CO2 so I have plenty of for recycling, just in case.
* Power pack: because my kerbals will die without electricity. Make sure you have an adequate continuous power source if you're going into a far away place, because those things run out of fuel eventually. And no, you cannot refuel them. More info on [here](https://github.com/BobPalmer/MKS/wiki/MK-V-%E2%80%93-Exploration#MKV_PowerPack)

### Non-TAC-LS Life Support:
* Bring enough supplies/snacks/whatever you need so that you can last for the trip AND at least 1/2 year after landing. I'll let the planning for you. It's also a good idea to have plenty to wait for a rescue mission to launch and arrive in case something unexpected happens.
* I suggest a MKV power pack, but in some cases solar panels+batteries may be adequate as well. (expert advice please review!)

### Mods parts:
* MK-II pioneer module:
  1. It contains an EPL survey station, and this will convert rocket parts into new base modules.
  1. You can replace the modular base for stock legs if you want, just remember to include the screwdriver, mallet etc somewhere else.
  1. Including flexotubes may make it easier when you need to connect newer modules.
* Enriched Uranium
  1. A small amount like 200U can feed a reactor for a long time, until you're well settled.
* MKV inflatable habitat (optional)
  1. It can greatly improve the efficiency of the pioneer's greenhouse.
* Fertilizer (optional)
  1. If you're planning on building an MKII Aeroponics sooner rather than later it can greatly help you extend your supplies. If you bring enough food until you can produce a steady food growth you shouldn't care about it.
* EPL:
  1. If you don't install it you can't build new modules in place, which is the idea going on here. However you can always get those new modules by launching them from Kerbin, if that's more of your style.
  1. Mallets and stakes are needed for choosing the location of newly produced modules (you can review EPL docs for more info later on, don't worry about it now).
* KAS/KIS:
  1. although MKS allows for disconnected bases, the first modules will probably need to be connected for your convenience. Anyway you'll need that for placing the EPL stakes in the ground.
  1. there will probably arise some case where you need to transfer resources from an incoming/to outcoming ship, use CC2 connectors for that

Feel free to replace parts if you're confident you can find something equivalent.

### Spot:
> Location location location

* If you're lucky enough as [BrutalRIP](http://forum.kerbalspaceprogram.com/threads/79588?p=2041511#post2041511) to find all resources in one place just go there and be happy. Now if you're more like a normal kerbal like me, aim now for a decent amount of water AND substrate while trying to maximizing other resources (specially MetalOre, Minerals).
* If it's not possible to get both, I'd choose water.
 1. TAC-LS: you definitely need water in your first spot if you're following this tutorial. Or else pack a lot of extra water and oxygen, to match your food levels.
* Refer to Stock Scanning/Scan Sat docs if you want to know how to find a nice spot.

You can always land in a boundary between 2 biomes, that may enhance your chances to get nearby everything you're going to need. See the [[resource finding|Resources:-Finding-&-Extracting-Resources]] page for more info.

# <a name="launch" /> Phase 1: first settlement
> Looking outward to the blackness of space, sprinkled with the glory of a universe of lights, I
saw majesty - but no welcome. Below was a welcoming planet. There, contained in the thin,
moving, incredibly fragile shell of the biosphere is everything that is dear to you, all the
human drama and comedy. That's where life is; that's were all the good stuff is.

- Loren Acton, Astronaut

## On the launchpad
* Right click the pioneer module, and make sure the "Vessel productivity" is greater than 0 (any number above 0.5 should be fine). If not, pick some less stupid kerbals, because these guys won't be able to build any single ship. Skip this if you're skipping installing EPL at all.

## In kerbin orbit and later
* Power Pack facts:
 1. Right click on your Power Pack and turn it on!
 1. It needs at least 1 crew on the same vessel for it to work
 1. And when that's an engineer you get wireless transmission for an unlimited amount of nearby MKS converters in a 2000m radius (I wonder if they contain Tesla Koils? But that's probably a state secret).
 1. its plutonium has a half life of (???) and cannot be neither refueled nor turned off. At least there's no good in it, you won't save any plutonium by doing that, same as on any RL RTG.
 1. it has an exponential decay as happens with any radioactive source.
* Pioneer facts:
 1. Greenhouse (Life support only): See your supplies level falling for a couple of days, then try turning on the Greenhouse (right click the pioneer module and click the "activate greenhouse"). You should notice how those levels fall slower, or if you're --lucky-- efficient enough, start rising again.
 1. A single greenhouse at 100% can provide enough resources for 2 kerbals. Or 4 when running at 200%.
 1. If you included a MKV habitat module right click on it and hit "deploy". Don't turn on any converters on it now, instead check out the pioneer's greenhouse effectiveness improvement
 1. Embedded Science Lab: it also contains a science station akin to the MPL lab, capable of holding up to 500 data and 500 science. Run any experiments that you have on board, like the Crew Report. Even if you already did that experiment, you should be presented with the option of processing it on your vessel using your scientist. Now, right click the pioneer module and hit 'start research'
 2. this is actually a stock function included in the Pioneer module, refer to stock docs for more info
 2. it can draw quite some amount of EC, so turn it off in case it drains your batteries

Efficiency will impact how fast your greenhouse will work, or any other MKS converter for that matter. If you get 200% it means you'll produce enough for feeding 4 kerbals. On the other hand, if you don't have enough machinery it will work proportionally slower. There's a lot more to know about it, go to the [[efficiency page|Efficiency-and-Load]] for detailed info.

## After Landing
Land on your chosen spot, and start having fun!

* MKS facts: you can EVA an engineer and whenever you get close to a particular part, right click on it:
 1. You should see a button for scraping, that will allow you to turn that part into recyclables at a 75% loss ratio.
 1. You can also ??? and convert them into specialized parts, which is a special resource that can't be produced outside KSC. More detail on those later.
 1. The Pioneer and most MKII modules can hold up to 2000 recyclables.
* Soil sampler facts:
 1. right click on it and hit "run analysis", for an accurate reading of crust concentrations of many resources of interest. If you use ScanSat biome locks this will unlock the biome you're in.
* Sifter facts:
 1. This is the simplest way of mining on another body: it's a shovel! Right click on the sifter and try mining something, to get the feel of it.
 1. It can get you water, substrate, minerals and metallic ore to get your base started! Just be careful to get a spot with at least 2.5% concentration, and make sure to have enough storage for them.
 1. You need a scientist to operate a sifter.
 1. They will flow through the vessel to containers anywhere on ship
* Pioneer facts:
 1. Remote tech mod users:  both the surface and orbital versions of the Pioneer module can act as command station. Now go get those 4 kerbals over here!
* TAC-LS important info:
 1. right click on the sifter, and turn on the water sifter. If you can't get water out of it go choose another spot immediately. Turn on the Soil Sample System and check the map, maybe you can find a slightly better spot close to you.
* (Insert USI-LS instructions here)
 1. The moment you start mining for water watch out for the levels of your supplies. Converters won't get you food unless they have a place to store oxygen and water as well. A temp solution is to install SmartParts mod, and produce a small "vessel" consisting of a Tac water hex can + SmartParts fuel valve. Whenever you get too much water dump some of it. Same for oxygen. Read the next chapter for learning how to do that.

Congratulations, your base is set, and ready to get bigger! Enjoy your new sunsets!

# Phase 2: getting ships built the MKS way
> To boldly go where no Kerbal has gone before

Congratulations! As soon as the first rocket parts shipment arrives you can produce your first module. You can get through this phase for aprox. 3000 Rocket parts if you're savy enough. Is there a best investment for your first batch of rocket parts than producing a rocket parts producer?

Rocket parts can be consumed by any Survey Station - like your Pioneer module - to build other vessels on site. If you're already familiar with EPL, you'll notice that MKS provides parts for an equivalent - but not interchangeable - production chain.

The big picture is turning mined MetalOre (the counterpart of MetallicOre) into metals,mined substrate into polymers, minerals into chemicals. Then all of this can be turner either into Rocket Parts or Machinery.

## 2.1 Starting your industrial imperium: the Fabricator
### Getting rocket parts
Plan A: landing a separate vessel within 50m from the pioneer module. Connect them with CC2 Kas connectors.
Plan B: if you can land within 750m of your mark you can try using a Logistics Rover. See its [tutorial here (WIP)](#LRover)


Notes: if this is your first Kas connection make sure you understand how to do it.

### SPH (allows better placement than the VAB here)

It costs about 3100 Rocket parts, and with my productivity on 0.835 took me some 6 days to build with EPL:

* Start with a Fabricator
 1. If you forget to bring a small item with you just open its inventory and add it there
* Put an octolander in each end.
 1. Deploy the legs so you make sure they're pointing the right way.
 1. right click in one of them, and change the texture to chemicals/polymers/metals
 1. right click the other one and change the texture to machinery/recyclables/rocket parts
* Put a FlexoTube in the center of each octolander
* Get yourself a MKV smelter on one of the gray nodes
* Get yourself a MKV workshop on the other gray node
* Get yourself a small MKV ILM somewhere. Right click it and set the texture to recyclables.
* put a ladder next to the exit so you can get your kerbals in and out

Maybe it sounds like too much, but we really need to stretch some resources to get a quick start.
Now get into your base, right click on the pioneer module and click "Open Gui". Choose the new craft, and click BUILD. If you use KAC it will create an alarm automatically for you (thanks to EPL).

Or launch it from Kerbin if that's your preferred style.

### Set up the new vessel
* When it's ready/arrives from Kerbin place it near the Pioneer module
 1. review EPL mallet/stakes usage instructions on [here](http://forum.kerbalspaceprogram.com/threads/59545?p=1692681&viewfull=1#post1692681) if you never did that
* Shake out the antenna and wireless power transmitter for the Fabricator: turn on its lights without having anyone on board
* Connect it to the Pioneer module. You can use KAS pipes, flexotubes or retractotubes.
 1. review how to make KAS connections on KAS docs
* Get some machinery for the Fabricator
 1. Transfer machinery from the Pioneer into the Fabricator  (It's stock behaviour: right click on the pioneer and alt+right click on the smelter - replace alt by right shift on linux)

### Learning about recycling
You don't need to worry about mining yet, as probably you have some recyclables around you. If not, look around for any rocket engines, tanks that you don't need. Get your engineer over there and scrap a little batch of them. You're not going far anywhere soon, so you better put them to good use. Just don't scrap everything right now, or a) you'll throw away the recyclables and b) you can have problems turning on any UKS converter.

* MKIII Fabricator Facts:
 1. Put your engineer into the fabricator so it gets more efficiency. And if your scientist is free put him there too
 1. Right click on it and turn on the recycler. It will turn recyclables into the raw products that you can mine (that's why we don't need a miner now)

 When your first batch of recyclables runs out go out there and recycle a little more, until you're able to get a decent amount of Rocket Parts.

### Producing the first batch of Rocket Parts
This section assumes you have some metals/polymers/chemicals available. If not, try either a) recycling recyclables (previous section), b) shipping resources from Kerbin, or c) producing them from raw resources (next section)

* MKIII Fabricator Facts:
 1. Turn on the Rocket Parts producer
 1. It will dramatically improve the EPL productivity, as long as they're in the same vessel (flexotubes or CC2 connectors can do that)
* MKV workshop facts
 1. The workshop can turn intermediate products into either Rocket Parts or Machinery
 1. It doesn't have a recycler
 1. The correct Fabricator setup involves having a MKV workshop somewhere in your base, or it will be extremely inefficient. However don't turn on any converters on the workshop, the right way is to use only the ones in the Fabricator.
 1. The workshop can work without a Fabricator, but it's not that efficient. And it would need specialized parts which cannot be neither obtained nor produced out of KSC
 1. Each MKV workshop added increases the Fabricator efficiency. You don't even need them in the same vessel.
* Smelter facts
 1. You can turn mined products into intermediary products, and feed them into a fabricator. However we won't be using it right now.

## 2.2 Big Drills
Now that you have a fabrication module and a smelter, start drilling everywhere to get MetalOre, Substrate,Minerals and get that base going. After getting a steady supply of those items you must have at least 4000U worth of rocket parts before going to the next phase.

Drills are expensive to build and power hungry to operate. Get as much drills as you can afford, because this phase is probably the slowest to ramp up.

If you can find any of these right where you are in a concentration above 2.5% you can mine them with your shovel. Consider mining in your local terrain even if concentration is low. You'll save on fuel/time/tanks, can take advantage of energy at night, and best of all, you won't lose your focus.

If you use any life support mod watch those resources closely, it's always easier to plan ahead of time than later, so you can pull in some tricks in time. Consider scrapping any non-essential ship but the pioneer and fabricator if an emergency arises.

### SPH building for rover
This rover can mine for all 3 types of raw resources that you'll need, but you can optimize it if you don't need to harvest all 3 things far from your base.

It costs approx budget 3000 Rocket Parts (need to check this)

* UKS parts
 1. 3 1.5m containers attached in a row (one for Minerals, other for Substrate, other for MettalicOre)
 1. MEU-750 Drill [Water/Minerals], attach to the right side of the containers
 1. MEU-500 Drill [MetallicOre/Substrate/Uraninite], attach to the left side of the containers
 1.
* Stock parts
 1. wheels (duh). You can probably use the RoverMax M1, but it may be more comfortable to use something more ruggedized.
 1. probe core
 1. batteries
 1. legs
 1. big solar panels (have a look at their [power output at different SOIs](http://forum.kerbalspaceprogram.com/threads/118819-PSA-Solar-panels-now-useless-past-Dres-%28as-it-should-be%29) )

 Tips: avoid driving with solar panels open or they'll probably fall off.
 If a wheel pops up you can repair it with any level 3 engineer (level=stars).
 Refer to the [resources concentration table](https://github.com/BobPalmer/MKS/wiki/Resources%3A-Finding-%26-Extracting-Resources) for knowing the statistic chances you have of finding something somewhere.

### Operating drills and smelter
* Soil sampler facts:
 1. drive your rover with the soil sampler menu opened, so you can see the concentrations on the go, and stop whenever you're satisfied
* Drills facts:
 1. Unless you have absolute zero concentration of a resource you'll be able to dig up something - although it will be proportionally slower
* Smelter facts:
 1. Move some machinery from the pioneer/fabricator into your smelter by stock resource transfer - right click both modules
 1. Right click and turn on the chemicals/metals/polymers producer, who will feed into your fabricator and produce moar rocket parts

## 2.3 Improving the industrial loop: The Refinery
Needs about
(WIP: under testing on the Mun)
Now you can pratically claim auto suficiency! In case you use any life support mod you still should have some decent amount of supplies left. Hang on, we'll solve that problem soon.

Build a refinery! Did you know that the smelter throws away aprox. 90% of the resources inputted? You'll notice a 10x improvement on the speed you can get rocket parts. Transfer some amount of machinery into them so they go above 0% efficiency. Turn on all its converters and off the smelter's.

It may be a nice time to build more machinery, you should still be counting on the initial amount of 2000 that you shipped from Kerbin.

## 2.5 Fuel Refinery
(WIP: under testing on the Mun)
The only thing possibly missing on your base is a source of enriched uranium. You already know how to replenish those, right? Here's how to produce it: drill for uranite, use the centrifugue in the fuel refinery and get yourself a [space beer](http://forum.kerbalspaceprogram.com/threads/99013) to celebrate.


## 2.4 Energy matters: the PDU
(WIP: under testing on the Mun)
If your energy source is running out/inadequate it may be a good idea to make your first PDU right now. If not, skip to phase 2.3 (big drills) and get back here later. Consider building some solar panels if you're on a stretch but have enough EC for spending the whole night alive.

This is an expensive part to build, it takes approximately 4000 Rocket Parts due to its heavy size.

If you decided to build your PID right now, you'll need a modest amount of Rocket Parts (less than 2000 for a PDU + MKII base?).

Once that's ready it's time to use that Enriched uranium that you shipped from the initial Kerbin Launch. Get your Enginner in EVA, get close to the PDU and right click on it. Click Maintenance and the Enriched uranium should be transferred to it. Transfer also some amount of machinery so it will get above 0% productivity. Any small amount will be sufficient right now to power your small base.

Take your engineer inside the PDU and power it up. Have a look on the available EC, if it's going down you may need more machinery. It's nice to know that whenever you have an Engineer inside a vessel that either has a PDU or a power pack you can transmit EC wirelessly up to a ? m range.

# Phase 3: Life support
(WIP: under testing on the Mun)
“A blade of grass is a commonplace on Earth; it would be a miracle on Mars. Our descendants on Mars will know the value of a patch of green. And if a blade of grass is priceless, what is the value of a human being?”
Carl Sagan

* Build some MKII Kerbitats, Aeroponics modules to get started with food production. Transfer some amount of machinery into them so they go above 0% efficiency.
 1. you need only one MKII kerbitat and Aeroponics to supply an unlimited amount of Kerbals
 1. you need at least one MKV agricultural and Habitation module, but each one you add will improve your efficiency proportionally
 1. Use only the converters in the MKII modules, they're more efficient than their MKV equivalents
 1. If you have 2 Kerbals you'll need the MKII converters running at 100% to get even. If there are 4 Kerbals you'll need 200%, etc.
 1. To improve your efficiency you can try raising happiness, available workspaces; putting more machinery into those modules; bring more kerbals into those modules; or getting an akademy to train your kerbals and get them more stars

* TAC-LS only: Remember your water needs may be covered from the start, and you get oxygen out of water and bring in new Kerbals. So the only thing you really need here is food.
 1. Watch out for max oxygen,water levels, because when they're full your habitat converter will stop working. Use the valve from Smart Parts mod to dump excess resources in an emergency (they can be installed with the screwdriver, refer to KIS docs).

# Phase 4: Other usefull gadgets
> Even at a million people you’re assuming an incredible amount of productivity per person, because you would need to recreate the entire industrial base on Mars

Elon Musk

## <a name="LRover" /> Phase 4.1: Logistics Rover
(WIP: under testing on the Mun)

## <a name="ILM" /> Phase 4.2: ILMs

## Phase 4.2 Orbital Logistics

# Phase 5
Profit! How about you get started again from Phase 1, this time you can launch from your new base.

The only drawback is that you can't build power packs in situ. Consider sending some solar panels along with fuel cells instead.
