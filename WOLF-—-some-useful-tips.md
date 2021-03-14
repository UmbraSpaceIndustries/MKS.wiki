WIP

If you are using the [latest pre-release](https://github.com/BobPalmer/USI_Constellation/releases/tag/2021.03.12.01) constellation, some of this info is already wrong. The constellation is a package with all Umbra Space Industries mods together. It is recommended to delete the previous installation when updating.

You can send comments or questions to [Tacombel](https://forum.kerbalspaceprogram.com/index.php?/profile/191092-tacombel/)

# Introduction

This is not meant as a step by step guide, so I recommend reading it from start to finish.

Some of design documents by Roverdude

[Introduction to WOLF](https://docs.google.com/document/d/1zft2Ka9gubOYQf4CQgvReTxpnP8_LQYNyHouEjQZqjw/edit)

[WOLF - Transport credits and routes](https://docs.google.com/document/d/1BEqW60RrnYiVJKpAIFHAUqhdBrzbwwQ7KsaJ8hZjH4w/edit)

[Resource Diagram](https://kerbal-forum-uploads.s3.us-west-2.amazonaws.com/monthly_2020_12/wolf.png.53d635bf5f1f4cc0e4e2f6286409d827.png)

If you want to check the forums for WOLF related posts, start here [WOLF is born](https://forum.kerbalspaceprogram.com/index.php?/topic/154587-111x-modular-kolonization-system-mks/page/393/)

Check [[WOLF — Industry without the part count]] if you haven't already for a step by step guide.

# General tips

A lot of WOLF parts are far to the right in the tech tree, but there is extra science when you perform a WOLF biome survey with the Surface Scanning Module. 50 for each biome in kerbin and 250 for each one in The Mun and Minmus. There are also science points for deploying depots.

The planner is your friend

Plan backwards

Karbonite is simpler. Although I am now replanning my logistics, sending ore everywhere, as I can convert it to LF, OX, MP, LH2, Fertilizer and several other fuels with convert-o-trons.

In Kerbin, make fuel from water

The surface scanner is considered a WOLF part when establishing a depot. It also stops hoppers joining a depot, so, if you get an alarm saying that "depots must be detached from other WOLF parts before deployment" look for a surface scanner in your ship and remove it.

When starting a depot, the MHU-100 doesn't need power to operate -at the price of wasting resources-, while the MHU-500 is more efficient.

Some resources (top area of the planner) have the same name that the harvestable resources (bottom area of the planner), but they are not the same.

There are products (fuel, food) that can be produced from recycling your waste, but there is not enough of it until your colony grows.

Every part that is connected to a depot needs all its prerequisites provided in advance, so if you are going to separate the modules in different launches you need to plan in which order.


# Cheatsheet to WOLF Modules

![](https://imgur.com/RzB54ca.png)

# Phase I - LKO station

I will add a Fuel Hopper to my LKO station to refill its Karbonite tanks. Then, with a BSX-100 Karbonite Distiller I can get water, LH2, Oxygen and monopropelant. With a BSP-125 Karbonite Converter I can get LF and oxidizer. Simple.
![](https://imgur.com/ciG55Cy.png)

To configure the module, check the available recipes in the previous pic, then press the button marked in black until the text marked in red shows the correct, recipe.

![](https://imgur.com/fEOjduQ.png)

And to resume, we need to bring 5 units of _WOLF Karbonite_ to the depot _Kerbin:Orbit_ for the hopper to work. To lift this to Kerbin:Orbit we need 5 route capacity and so, I launch a cargo rocket to LKO. As a guide for design, the TC cost is the mass in tons that is lost between the origin and the destination while the Cargo Space of the route is the mass of the ship in tons when you close the route.

![](https://imgur.com/zomRKKx.png)

After connecting it to the depot I increase my cargo space by 2 at the cost of 7 _Transport Credits_, so to transport my 5 Karbonite to _Kerbin:Orbit_ I will need 3 rockets, for a total of 21 TC in Kerbin:KSC (Now you need TC in the depot to connect the route and know the capacity it provides. In the future this will change and you will know the capacity of the vehicle before connecting it to the depot so you can test several designs until you find what you need and then start developing the depot to provide the necessary TC)

With this data go back to the VAB, open the planner and drag 3 x Transport Module and 1 x MHU-500 Bulk Harvester (Karbonite) and keep adding modules and crew until all the negative numbers dissapear.

This is one that will provide 10 Cargo Space for 29 transport Credits.

![](https://imgur.com/GD2uaNe.png)

# Routes

Plan your routes ahead. You can modify what is transported by a route, but you can't recover the TC invested. Think about, for example, a base at the Mun. I can make a simple ship that will create a route with 3 cargo space at my Mun Base. Mass at the launchpad is 50 Tons.

![](https://imgur.com/rZMjb6h.png)

If I take it directly from KSC to the Mun it will cost 46 TC payed at KSC. But I can divide the trip in legs.

1- KSC-->LKO: Mass in LKO 8T-->Cost 42 TC, so I have a route of 8CS for 42TC payed by KSC 

2- LKO-->LMO: Mass 6T-->Cost 2TC, so I have a route of 6CS for 2TC payed by LKO.

3- LMO-->Mun: I discard the stage that took me to the Mun before starting the WOLF route calculator, so I start with 4T. Mass landed 3T--> Cost 1TC

The second option is going to be more cost effective TC wise, but it implies setting up TC infrastructure in LKO and LMO.

And the second option is more flexible. If I stop using my Mun base, in the first case all 46 TC at KSC are lost, while in the second case I can use the first leg to carry things to LKO.

By the way, this ship is horrible. Previously I sent another one that was 10CSx29TC to LKO.

# Phase II - Kerbin SOI

Time to transport things to the moons and back.
We need TC to move resources to and from the depots, but we can't transport TC, so we need to manufacture them in orbit.
* In the VAB, open the WOLF Dashboard, select planner and with the arrows select Depot _Kerbin:Orbit_
* Drag a WOLF transport module to the build area
* Start adding modules as necessary to cover all necessities but resources. To get 10TC to use in routes from _Kerbin:Orbit_ I had to add:

Habitation x 1
PPD x 2
Maintenance x 1
Transport x 1
Life Support x 1
Several crewmates

![](https://imgur.com/tYpY4Lw.png)

* Finally I need 4 x fuel, 4 x material kits and 5 x water which I lift from Kerbin.

I check the WOLF Dashboard and see I am missing some resources

![](https://imgur.com/qNgrTG0.png)

so I start adding modules to get the resources I need while solving all the negatives in the planner

![](https://imgur.com/5MlWzNp)

And then transport the resources to Kerbin:Orbit_ depot to make the TC module in orbit work.

For Kerbin SOI created this ship. It creates 13 Cargo Space from Kerbin:Orbit to Mun:Orbit for 4 TC.
![](https://imgur.com/J16wNfS.png)

And use this route to take suplies to Mun:Orbit
![](https://imgur.com/XmEp7o0.png)

LifeSupport Hopper arriving to Mun Station. You can see 2 Fuel Hoppers and a lander. As the lander has a Surface Scanner it is necessary to undock it every time I want to connect a hopper to the depot.
![](https://imgur.com/sZ9wH3B.png)

Everything working. A continuous supply of Karbonite, supplies and monopropellant, directly from Kerbin.
![](https://imgur.com/3u6Oqlr.png)

# Phase III - Mining Planets

When you have your orbital depots working, you can start to plan your planet and moon infrastructure. The mechanics are the same, go to the VAB, select in the planner your preferred biome (you can plan for any biome that you have scanned. It is not necessary to stablish a depot) and start adding the required modules, starting from the final product. It is not going to be easy.

This is what you need to transport or build in the chosen biome to get 10 Transport Credits. If you use this Cargo Space to take Karbonite to orbit you will be able to connect 2 x Fuel 3.75 hoppers able to produce 4000 units/day

![](https://imgur.com/nRjmQoa.png)

And checking the harvestable resource part at the bottom of the planer tab I can see that although I added the extractors for all the necessary resources, there are some that are missing, so I will have to get them elsewhere and bring them here.

![](https://imgur.com/xEtwmPI.png)

It is possible, like in Minmus in this example, that some resources are not present in the whole planet. In this case you can import them or use indirect production chains, using extractors. You can then dump the harvesters that where allocated for that.

![](https://imgur.com/cJ9ZFdd.png)

This is the final result, where I am missing MetallicOre and will bring it from Minmus:Lowlands. Also, you can use the figures in column Harvested to search for a convenient biome to stablish your base. Those are the Harvestable Resources that you need in place, assuming you get your oxygen from water.

![](https://imgur.com/kbbNIye.png)

It is useful to design the full infrastructure and then, in the planner, switch the target depot at the top until you find the place where less resources are missing. Or, if you have knowledge of the geography, plan all the supply chain so you minimize the distance to the rest of the resources. Remember that on land you can have free (TC wise) routes using electric rovers.

By the way. I said it was going to be difficult. And you still have to take it to its destiny.

![](https://imgur.com/F2vgogf)

# Phase IV - Supporting your base

Just as with the stations, you can mix an MKS base from your WOLF depot. Just keep in mind that in most cases it is going to be easier to supply directly from Kerbin Orbit than setting up local infrastructure, so the decision of what you are going to do is a matter of choice. Economically is not worth.

Usually I set up a base that is capable of supporting itself just bringing fertilizer. The supply ship to the left has 4500 fertilizer, enough for +5k days worth of suplies.

![](https://imgur.com/rmWhff1.png)

If I want to advance toward autonomy I can set up a depot that produces fertilizer, like this one.

![](https://imgur.com/n6aQYbC.png)

Or instead of fertilizer supply food directly. Or I could take a ship and create a route between Kerbin and my base and supply the fertilizer directly from KSC.

This ship provides 3 cargo space for 46TC from KSC to The Mun.

![](https://imgur.com/HMCgiHC.png)

Then I expand my infrastructure in KSC with 45TC and 2 fertilizer for 3.5 million and setup the route.

![](https://imgur.com/QTo9JFq.png)

And the only remaining thing is to move a hopper to my Muna base.