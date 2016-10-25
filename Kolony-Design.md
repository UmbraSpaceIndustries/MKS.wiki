_**This page needs to be updated for 0.50**_
---
---
No matter what kind of Kolony you're developing, they all need certain things.  This page will tell you how to design a Kolony to satisfy your Kerbal's basic needs to be satiated, comfortable, efficient, and happy.

##Supplies
Kerbals need to eat. You may be tempted to simply pack many tons of `Supplies`, but this turns out to be suboptimal for longer missions. Instead, pack a small amount of supplies, and use the produced `Mulch` in a greenhouse with `Fertilizer`! Each unit of `Fertilizer` is worth NINE supplies, as long as your greenhouses have enough throughput.  In this way, you only pack enough `Supplies` to last until you can deploy the greenhouse, and use the rest of the mass for `Fertilizer`.  Check out [Life Support Converters](https://github.com/BobPalmer/MKS/wiki/Converters#life-support) to see what size of greenhouse is good for your Kolony, and [[Life Support]] for a general overview.  It's also a good idea to pack in a strong Life Support Recycler, as that will reduce the demand greatly. These recyclers also stack! 

Name            | Kerbals  |% Recycled 
----------------|----------|-----
RT-500 Recycler |1         |60
MK-V Habitation |2         |25
MK-V 'Scout' Command Pod |2         |25
MK-V  Agriculture |2         |25
OKS Hab Ring |5         |25
OKS Agriculture |5         |25
UKS Aeroponics |5         |50
Stock MPL|5|70
UKS Pioneer |5         |75
UKS Kerbitat |5         |90*
\*=Consumes water

##Habitation
_Note: this only applies to installs including USI-LS._

Even if properly fed, Kerbals can get cabin-fever or homesickness.  A Kerbal will not enjoy spending more time in a single vessel than it is rated for.  You can help them by transferring them to a new vessel - even if just stretching their legs in the rover and returning!  A Kerbal will also count down how long until they get homesick.  If they are away longer than the *BEST* Habitation rating they've ever seen, they will become homesick.  This value never resets until they return to Kerbin.

Name            | Extra Habitation Rating (Kerbal-Months) |Hab Multiplier 
----------------|----------|-----
MK-V Habitation |3.75         |0
OKS Hab Ring |6.25       |0
PPD-10 Hitchhiker Storage Container|12.5|0
UKS Aeroponics |0         |+125%
Stock Cuopla|0|+176%
UKS Kerbitat |0         |+300%
Any part with crew capacity X|X|0
Note: Hab Multipliers stack additively (two Kerbitats will give +600% base value, not +900%).

##Spaces
So now your Kerbals are fed, and aren't getting homesick in LKO.  In order for them to be good at whatever job you give them, they're going to need space to work, and space to live in.  These are both separate from the Hab-Rating, even though large Crew Capacity will help all of them.  Workspaces are only counted in individual vessels, while Living Spaces are counted from the entire Kolony (within 100m).  In either case, Kerbals like to have one space of each type per crew, and can benefit from up to 3x that in Workspace and 1.5x that in Livingspace.

Module Name     | Workspace|Living Space 
----------------|----------|-----
MK-V 'Koala' Colony Pod|1|0
MK-V 'Scout' Command Pod|1|0
MK-V Inflatable Workshop|4|0
MK-V Agricultural|1|0
MK-V Habitation|0|4
UKS Aeroponics|1|0
OKS Agriculture|2|0
OKS Habitation Ring|0|10
OKS Inflatable Workspace|4|0
MKS Workspace|2|0
MK-III Fabricator|5|0 
MK-III Nuclear Processor|5|0 
MK-III Refinery|5|0 
MK-III Sifter|5|0 
Part with Crew Capacity X|X/4|X/10

An off-site matrix combining Livingspaces, Workspaces, Habitation, and Life Support Recycling for all relevant parts is located [here](https://docs.google.com/spreadsheets/d/1CBh6OPvjKjI6SW3rmLt14mUWgv9FEbdCsMQ7PTXK7XU/edit?usp=sharing) under the 'Spaces' sheet.

##Loneliness
Kerbals are social creatures at heart.  Unless there are 5+ Kerbals at a Kolony (within 100m, including the vessel itself), the Kerbals that ARE there will get lonely and less productive.  Their overall efficiency will be multiplied by 20% * (# of kerbals).  If there are NO Kerbals present, your AI system will be interminably lonely, and no UKS converters will function!

##Synergy
Some parts or modules are greatly aided by having another part nearby to work with.  As long as the primary part has an efficiency part within 500m, its own efficiency will be boosted automatically.  There is no limit to the Efficiency boost provided in this way.  These boosts are also listed on relevant part entries, but are collected here for ease-of-reference.

Primary Part|Efficiency Part|Boost
---|---|---
MK-III Mobile Refinery|MK-V Smelter|+100%
MK-III Mobile Refinery|MK-V Sifter|+100%
MK-III Mobile Refinery|OKS Workspace|+100%
MK-III Fabricator|MK-V Workshop|+100%
MK-III Fabricator|OKS Workspace|+100%
MK-III Sifter|MK-V Smelter|+100%
MK-III Sifter|MK-V Sifter|+100%
MK-III Sifter|MK-V Crusher|+100%
MK-III Sifter|OKS Workspace|+100%
OKS Aeroponics|OKS Agriculture|+500%
OKS Aeroponics|Nom-O-Matic 25000|+400%
MKS Aeroponics|MK-V Agriculture|+200%
MKS Aeroponics|Nom-O-Matic 25000|+400%


##Further Design
If you've satisfied all the requirements above, you should have a Kolony full of happy efficient Kerbals for a long time.  If you want more, check out [[Converters]] to see how to start up off-world industry, [[Efficiency and Load]] for a lot of math behind how to make your base more productive, or [[Logistics]] to link multiple bases together.







