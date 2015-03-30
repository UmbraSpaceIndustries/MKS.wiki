[WIP]


## Help! My (insert module here) isn't working!

To troubleshoot any MKS module, you should start by right clicking on the module and examining the information provided in the right click menu. Near the top will be the reactions currently enabled in the module, along with their status. The headings below address the various error messages the MKS system will give.

Alternatively, go through the following checklist:

* Are all of my modules connected? (KAS pipes, MKS/OKS tubes, and docking via docking ports are all valid connections)
* Are the [[necessary inflatables|FAQ#no-habitationagricultural-module]] attached and inflated?
* Are all the [[required resources|Reactions]] for the reaction present?
* Is there storage space for the resources required for the module? (e.g. The Kerbitat and Aeroponics use Biomass and Compost but do not have storage for them!)
* Are you using [[high star engineers and scientists|FAQ#kerbal-experience-and-skills]]?

If you can confirm that you have done all of the above, and the system still isn't working, consider taking your problem to the [[forums|http://forum.kerbalspaceprogram.com/threads/79588-0-24-2-USI-Kolonization-Systems-%28MKS-OKS%29-%280-20-6%29-2014-08-26]]. (Remember to include your error_log.txt and screenshots if possible. It helps a lot!)

***

###Not enough (insert a given resource here)

The module is lacking a specific resource. Make sure that you have enough the necessary resources available on the station or base.

NOTE: Some resources, such as [[Machinery|Resources#machinery]] are not converted; however, they are required, and they *cannot be shared between simultaneously active modules.* E.G., if I have a one module that requires 350 Machinery to operate, and another that requires 350, I will need 700 total if I wish to have both modules active simultaneously at 100%. 

However, modules with multiple reactions on the same module will not require separate quantities of the non-consumable resources to function. I.E., if a module has two reactions on a module which require 350 Machinery, I will still only need 350 Machinery stored in the module if I activate both reactions at the same time. (Not 700)

###<a name="No Habitation/Agricultural Module"></a>No Habitation/Agricultural Module

The [[Kerbitat(tm)|Kerbitat(tm)]] and the [[Aeroponics Module|Aeroponics Module]] both require at least one [[Habitation Module|Inflatable Habitation Module]] or [[Agriculture Module|Inflatable Agriculture Module]] respectively in order to function. The required modules do *not* need to be directly attached to the Kerbitat or Aeroponics module in order to function. However, they do need to be attached to the same vessel, and they do need to be inflated.  Each additional inflatable will give an additional 100% efficiency, more or less.

###<a name="Kerbal Experience and Skills"></a>Kerbal Experience and Skills

Kerbal Experience and Skill affect how much work each kerbal can do.  Each skill has a base rate (pilots = .5, scientists = 1, engineers 1.5) that is multiplied by 1/2 the number of stars they have, with a minimum of .05.  A 5 star engineer is worth 3.75, a 3 star scientist is worth 2.5, a 0 star pilot .05.

A base with 4 0 star pilots will rapidly devolve into a fraternity house.  A base with 4 5 star engineers will be so clean you could eat snacks off the floor.

MKS/OKS currently does not utilize the Courage or Stupidity ratings, however EL does factor Stupidity in the Productivity and Vessel Productivity calculations.  Hire any Scientists and Engineers with Stupidity < .25 you see in the Astronaut Complex. 

## The right clicking on the Kerbitat shows a line which says "Efficiency: 25% [0k/1.5s/1m/0c]" What do k, s, m and c mean?

[See here](http://forum.kerbalspaceprogram.com/threads/79588?p=1386836&viewfull=1#post1386836): 0 effective Kerbals in the module (adjusted by [[kerbal experience and skill|FAQ#kerbal-experience-and-skills]]
1.5 workspaces in the vessel(a Kerbal can use up to three).
1 module reaction is currently active across the whole vessel.  More reactions decrease the work available per reaction.
0 effective crew in this module

## How many kerbals can fit in a station?

This is a difficult question to answer a priori because of the large number of variables.  The best and recommended way is to start small and work your way larger, but who has time for that?

A good rule of thumb is that every EXTRA habitat and agriculture inflatable beyond the first adds that much more capacity to the base.  This leaves extra capacity for [[catching up|FAQ#catching-up]] reactions when the station is brought in-focus after long times away.  So if you want an OKS base to hold 10 kerbals, start with 2 hab rings (10 kerbals for each additional) and 4 agriculture domes (5 kerbals for each additional).  Make sure you have at least level 1 engineers in the kerbitat and aeroponics.  The extra reactions will require power from the PDU and more punchcards from the C3, so you might need 1 kerbal in each.  For a small base population you can get away with leaving the PDU and C3 empty (empty you get 25% efficiency).

To understand how close to capacity you are running, compare the Efficiency number vs the reaction number after you have completed [[catching up|FAQ#catching-up]] reactions.  If the reaction number is the same as the efficiency number, you are at or above capacity.  Increase inflatables, get better kerbals (experience or skill), or start drawing straws.

##Catching Up
When off-focus, reactions don't actually occur.  When the station is brought back into focus, the reactions are "background processed" immediately.  This might leave some intermediate products since they weren't available for later processing steps until after the background processing completed.

To make sure your base is working, keep plenty of intermediate storage for all intermediate products, and focus your base periodically to give the reactions a chance to run. Start with 1 day, and increment as you feel comfortable.  Use Kerbal Alarm Clock to create a periodic alarm that resets when it triggers.
