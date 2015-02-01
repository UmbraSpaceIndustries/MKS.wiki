# Intermediate Resources, Refueling & Maintenance

So far we've established a station/base, found and harvested resources, started processing them and developed some improved life support functions. In this tutorial we'll look at:

1. [Intermediate Resources](#1-intermediate-resources)
2. [Refueling](#2-refueling)
3. [Maintenance - Spare Parts and Machinery](#3-maintenance---spare-parts-and-machinery)
     
If you're reading this I will assume you know how to establish a base, add and attach modules, harvest resources etc. If you're not sure about any of that, check out the previous tutorials.      

**Remember, before you launch any new payloads for your station/base, use the checklist:**
- Does my new module have enough **Machinery + Spare Parts**?
- Do I have **storage** for the required resources, intermediate and end products?
- Can I **attach** it?
- Do I need to bring more **Kerbals**?
     
## 1. Intermediate Resources

So you've managed to create some Metal, Polymers and Chemicals. Congratulations. The next step in the production chain is turning these into useful components that you can use to make pretty much everything else in USI Kolonization Systems. 

### The MK3 Fabricator

![](https://cloud.githubusercontent.com/assets/10761194/5989396/71e3f3b2-a97e-11e4-8bff-a04761924b7f.png)     

Welcome to the dawn of your industrial complex, starting with the MK3 Fabricator. It contains all the necessary equipment (providing you remember to include the Machinery and Spare Parts!) to turn all those basic resources into the intermediate Tier 2 resources - **Electronic, Structural and Mechanical Parts.** Everything else you'll need is fabricated from these parts; Machinery and Rocket Parts and made from these three resources. 

- Right click option: Start/Stop Electronic Parts. Made from Polymers and Chemicals. 
- Right click option: Start/Stop Structural Parts. Made from Metal and Polymers. 
- Right click option: Start/Stop Mechanical Parts. Made from Chemicals and Metal. 
     
Add one of these to your station or base, complete with the necessary storage for the parts you'll be making, and you'll be one step closer to a self-sufficient industrial complex. 
      

## 2. Refueling

Arguably one of the most important features of any station or base is creating the ability to refuel and replenish ships. Now that we've created additional Food, Water and Oxygen from local resources (check [the previous tutorial](https://github.com/BobPalmer/MKS/wiki/Tutorial-02-Jan-15) if you missed it), we'll look at the two ways we can use local resources to make Liquid Fuel, Oxidizer and more. 

### 1. Karbonite-based refueling

![](https://cloud.githubusercontent.com/assets/10761194/5989392/716cde80-a97e-11e4-975e-02a787108e6c.png)![](https://cloud.githubusercontent.com/assets/10761194/5989390/713dbfd8-a97e-11e4-98d6-54ce93f26d1a.png)![](https://cloud.githubusercontent.com/assets/10761194/5989391/7151a656-a97e-11e4-879f-9da0b540abce.png)     

The most straight-forward method of obtaining fuel is through the use of the Karbonite mod, developed to work with USI Kolonization Systems. The drills and converters will be familiar to anyone who's used Kethane or similar mods before. It works as follows:

- **Karbonite drills** extract the Karbonite from the surface
- **Karbonite tanks** store the extracted Karbonite
- **Karbonite converters** convert Karbonite into either Liquid Fuel or Oxidizer (or LFO mix, which does both at the same time)
- **Karbonite distillers** distill Karbonite into either Liquid Hydrogen or Monopropellant.     

The converters and distillers come in two distinct sizes; 1.25m and 2.5m. The 1.25m variants are much lighter, but much less efficient - converting at a ratio of about 8 Karbonite per 1 unit of LFO mix. The 2.5m variants are the most efficient, but at a significant cost in weight.     

Karbonite components are not manned modules, they're simple pieces of equipment that can be added onto your base or station to provide a cheap and easy method of converting local Karbonite into useful resources. All they require is power, and storage for the raw and finished resources. For more information, check out the Karbonite mod. 

### 2. The MK3 Fuel Refinery

![](https://cloud.githubusercontent.com/assets/10761194/5989389/7129025a-a97e-11e4-98c7-8863fa96f546.png)     

Not to be confused with the MK3 Refinery, the MK3 Fuel Refinery is capable of turning large quantities of water into either LFO mix (Liquid Fuel and Oxidizer) or LH2 and MP (Liquid Hydrogen and Monopropellant). Like all other USI Kolonization System modules, it must be manned, connected to your base/station, and have enough available Machinery, Spare Parts and storage for it's modules to work correctly. 
     
Additionally, the MK3 Fuel Refinery can assist the Biolab by creating additional Biomass from Substrate and Water. 

- Right click option: Start/Stop LFO. Converts large quantities of Water into LFO. 
- Right click option: Start/Stop LH2/MP. Converts large quantities of Water into Liquid Hydrogen and Monopropellant. 
- Right click option: Start/Stop Biomass. Converts Substrate and Water into Waste Water, Biomass and CO2.      

**A word of caution:** It is not advisable to leave the MK3 Fuel Refinery's modules activated and unattended. Each converter consumes 30 units of water per second, a total of 60 when running at 100% efficiency, more if the efficiency rating is higher. As Kerbals require Water to stay alive, it is advisable to have a large storage of water before using the MK3 Fuel Refinery as the conversion process **cannot be reversed**!

## 3. Maintenance - Spare Parts and Machinery

(WIP)

By now you've probably noticed that the modules you're using have much less spare parts available compared to the initial Life Support modules. The MK3 modules for example, may only have a few hundred days worth of spare parts when running at 100% efficiency. You may have also noticed something else:    

**All modules (except the Machinery Plant) slowly consume Machinery and SpareParts to function, converting them to recyclables in the process.**   

So eventually, you're going to need a way to replenish these spares, and replace the worn-out machinery that is slowly being used up. As your spare parts will probably run out first, and are not a resource that can be transferred between parts, lets look at replacing them first. 

### 1. EVA maintenance

Provided you have a suitable container of spares attached to your base, all you need is an engineer and a quick EVA to replenish these parts. Just EVA your engineer, walk over to the module, right click on it and select "perform maintenance". 

[wip]

This will transfer any spare parts and machinery from available storage to your module. 

**Note: At the time of writing this feature only works with spare parts from radial supply tanks and Inflatable Logistics Modules**

### 2. Automatic Transfer

![](https://cloud.githubusercontent.com/assets/10761194/5989395/71bcbd88-a97e-11e4-9985-4eef7d35dcd0.png)     

Introducing the MK3 Mobile Repair Shop. This module can recycle your recyclables, and create spare parts out of Metals, Polymers and Chemicals. In addition to this, **if the module is fully manned, it will automatically distribute Spare Parts to all the attached modules.**    

- Right click option: Start/Stop SpareParts. Creates Spare Parts out of Metal, Polymers and Chemicals. 
- Right click option: Start/Stop Recycle: Convert Recyclables back into Chemicals, Polymers and Metal. 
     
Simply add one of this to your station/base and you'll never have to worry about spare parts again - provided it's kept supplied of course!    

But what about Machinery, I hear you ask?

![](https://cloud.githubusercontent.com/assets/10761194/5989393/717e9238-a97e-11e4-8b70-8622ba416acf.png)     

The MK3 Machinery Plant, for all your Machinery needs. This module can take all those Electronic, Structural and Mechanical parts you've been making and turn them into Machinery and Rocket Parts. As Machinery can be transferred between parts, it will automatically fill up all available storage spaces as they're produced, so you don't have to worry about manually transferring or going on EVA.       

- Right click option: Start/Stop Machinery. Makes Machinery out of Electronic, Structural and Mechanical Parts. 
- Right click option: Start/Stop Rocket Parts: Makes Rocket Parts out of Electronic, Structural and Mechanical Parts. 
     
---

There we have it. We've introduced intermediate Tier 2 resources, discussed refueling options and introduced two additional modules to make your station/base more self-sufficient.     

Move on to the [final tutorial](https://github.com/BobPalmer/MKS/wiki/Tutorial-04-Jan-15) to find out how to use those Rocket Parts!