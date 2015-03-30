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

## The right clicking on the Kerbitat shows a line which says "Efficiency: 25% [0k/1.5s/1m/0c]" What do k, s, m and c mean?

[See here](http://forum.kerbalspaceprogram.com/threads/79588?p=1386836&viewfull=1#post1386836): 0 Kerbals in the module
1.5 workspaces (a Kerbal can use up to three)
1 module reaction is currently active
0 effective crew in this module

## How do I know how many kerbals I can fit in a station?