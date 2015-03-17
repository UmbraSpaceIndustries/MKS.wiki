### Science Lab
A mobile research center with full science lab facilities, as well as equipment for the enrichment of nuclear fuel.

NOTE: This module counts as a Mobile Processing Lab for base contracts.


#### Basic Parameters
* Mass (dry): 4.5 t
* Mass (functional): 10.58 t (need to validate)
* Crew capacity: 2
* Cost (dry): 80000 &#x20ad;
* Cost (functional): 102650 &#x20ad; (need to validate)
* Category: [[MKS Tier 2 (Manufacturing)|MKS Tier 2 (Manufacturing)]]
* Tech required: specializedConstruction

#### Storage Capacity
**Resource** | **Initial** | **Max** | **Max required<br>for generators** | **Mass (max) [t]**
:---------- | :----------: | :----------: | :----------: | :----------:
[[Machinery|Resources#machinery]] | 0 | 350 | &#x2713; | 5.67
[[ElectricCharge|Resources#electriccharge]] | 10000 | 10000 |   | 0.0
[[DepletedUranium|Resources#depleteduranium]] | 0 | 150 |   | 0.0
[[EnrichedUranium|Resources#enricheduranium]] | 0 | 150 |   | 0.0
[[SpareParts|Resources#spareparts]] | 0 | 5 |   | 0.0

#### Converters
These numbers assume 100% efficiency.  Adjust numbers according to your actual efficiency, based on a ratio to 100%.  For example, if you are at 50% efficiency, divide numbers below by 2.

Converters only function up to the available inputs or space for outputs.  If an input is being provided at less than the rate below, the converter will run at less than full capacity.

#### Enriched Uranium (Centrifuge)
      RecipeInputs = Uraninite, 0.00085, ElectricCharge, 6,SpareParts,0.0000002125,Machinery,0.0000002125,PunchCards,0.00085
      RecipeOutputs = EnrichedUranium, 0.00085, False,Recyclables,0.000000425,true

**Resource** | **Units (per Kerbin day)** 
------------ | ------------- 
[[EnrichedUranium|Resources#enricheduranium]] | **0**
[[Recyclables|Resources#recyclables]] | **0**
[[Uraninite|Resources#uraninite]] | -0
[[ElectricCharge|Resources#electriccharge]] | -0.0
[[SpareParts|Resources#spareparts]] | -0
[[Machinery|Resources#machinery]] | -0
[[PunchCards|Resources#punchcards]] | -0

#### Enriched Uranium (breeder)
      RecipeInputs = DepletedUranium, 0.00085, ElectricCharge, 18,SpareParts,0.0000002125,Machinery,0.0000002125,PunchCards,0.00085
      RecipeOutputs = EnrichedUranium, 0.000425, False,Recyclables,0.000000425,true

**Resource** | **Units (per Kerbin day)** 
------------ | ------------- 
[[EnrichedUranium|Resources#enricheduranium]] | **0**
[[Recyclables|Resources#recyclables]] | **0**
[[depletedUranium|Resources#depleteduranium]] | -0
[[ElectricCharge|Resources#electriccharge]] | -0.0
[[SpareParts|Resources#spareparts]] | -0
[[Machinery|Resources#machinery]] | -0
[[PunchCards|Resources#punchcards]] | -0

#### FAQ