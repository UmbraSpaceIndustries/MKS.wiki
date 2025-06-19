You can access the Kolonization Dashboard by pressing either the ![Kolony Button](https://github.com/dboi88/USI-MKS-KSPedia/blob/master/MKS%20KSPedia/Assets/Pages/kolonybutton.png) button on the stock tool bar or ??? if you use Blizzy's Toolbar.

From here you can monitor your **Kolony Statistics, Local Logistics, Planetary Logistics, or Kolony Inventory**.

# Kolony Statistics
Kolony Bonuses are accrued by kerbonauts spending time on the relevant body and which stat they contribute to depends on their [[specialisation|Crew-Skills-Impact-on-Parts#crew-skills-breakout-table]] (FundsBoost contributes to Geology rating, ScienceBoost contributes to Botany rating and RepBoost contributes to Kolonization rating). As these points are generated, in addition to providing [[production|Functions-(Efficiency-and-Load)#planetary-bonuses]] and [[habitation|Functions-(Habitation)#habitation-and-homesickness]] buffs, they will also generate their namesake resources over time, which can be collected from a Pioneer module on the vessel containing the points-generating crew.

# Local Logistics
From the Dashboard, resources can be manually transferred from one vessel to another within the 150m range, as long as one or both of the vessels has the resource for transfer stored in a local-logistics-enabled container. This is especially useful for refueling landed vessels or loading/unloading cargo shuttles without having to physically link them to whatever vessel has the resource.

Transferring requires that at least one of the vessels is crewed ([code](https://github.com/UmbraSpaceIndustries/MKS/blob/ed0f6aa6047a34e1d0b6bfd6e26c0aa58b363cec/Source/KolonyTools/Kolonization/ManualLocalLogistics.cs#L65)). Moreover, it does not work in space/orbit but only in state "landed" ([code](https://github.com/UmbraSpaceIndustries/MKS/blob/ed0f6aa6047a34e1d0b6bfd6e26c0aa58b363cec/Source/KolonyTools/Kolonization/ManualLocalLogistics.cs#L51)).
This prohibits refueling of newly built vessels (through [Konstructors](https://github.com/UmbraSpaceIndustries/MKS/wiki/Parts-(Konstruction))) in space/orbit without manually docking them first (e.g. by using a tug).

# Planetary Logistics
You can also now view the status of Planetary Logistics (PL) in the same Dashboard. This simply displays the total amount of each resource currently stored in PL.

# Kolony Inventory
This dashboard shows all resources used in the currently focused colony. Items that are decreasing are red, items increasing are green, and items with no change are grey.  Four attributes are shown for each resource: Resource name; inventory amount (as a bar and number) shown as a percentage of the amount available compared to the storage available; Rate of increase/decrease per second; and Supply, the estimated time remaining for that resource at current consumption.