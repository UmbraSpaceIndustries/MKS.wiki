_Current as of UKS v0.50._

Nuclear Reactors are a great means for producing large amounts of `ElectricCharge` over long times.  To help with base building, MKS has added four new reactors, differing in size and efficiency.

A reactor's efficiency (_Eff<sub>(reactor)</sub>_) is expressed as the ratio of the `EnrichedUranium` going in to the `ElectricCharge` produced.

> Eff<sub>(reactor)</sub> = `ElectricCharge` / `EnrichedUranium`

Nuclear Reactors take 3 units of `EnrichedUranium` and produce large amounts of `ElectricCharge` while also producing 2 units `DepletedFuel` and 1 Unit `XenonGas` as byproduct.  

> x`EnrichedUranium` = Eff<sub>(reactor)</sub>*x `ElectricCharge` +  <sup>2</sup>/<sub>3</sub> x `DepletedFuel` + <sup>1</sup>/<sub>3</sub> x `XenonGas`

Using these reactors then becomes a matter of choosing how much `ElectricCharge` your ship needs at peak operation, and choosing the appropriate reactor.  You'll need to add the appropriate stock radiators to manage the heat.  If necessary, more fuel can be packed from base, or mined on site.  Engineers on EVA can service the reactors to load more fuel and offload the waste.

Note that all units shown below _per hour_.

## Production and Efficiency

|Part|EnrichedUranium|DepletedFuel|XenonGas|ElectricCharge|Efficiency (M)|
|:---|--------------:|-----------:|-------:|-------------:|-------------:|
|MKS Nuclear Reactor (0.625m)|0.000432|0.000288|0.000144|108000|250|
|MKS Nuclear Reactor (1.25m)|0.002808|0.001872|0.000936|828000|294|
|MKS Nuclear Reactor (2.50m)|0.0216|0.0144|0.0072|5580000|258|
|MKS Nuclear Reactor (3.75m)|0.06048|0.04032|0.01944|16200000|267|

## Heat

The heat produced by reactors must be managed.  Reactors need to achieve a minumum temperature before they can produce any `ElectricCharge`, but must be maintained below a maximum temperature or they'll shut down.

|Part|Optimum Temp|Max Temp|Insulation|Req'd Cooling (kW)|Max Cooling (kW)|
|:---|:----------:|:------:|---------:|:----------------:|:--------------:|
|MKS Nuclear Reactor (0.625m)|1000|4000|0.01|200|200|
|MKS Nuclear Reactor (1.25m)|1000|4000|0.01|400|400|
|MKS Nuclear Reactor (2.50m)|1000|4000|0.01|800|800|
|MKS Nuclear Reactor (3.75m)|1000|4000|0.01|1600|1600|

## Storage

The reactors also have storage for the `EnrichedUranium` and `DepletedFuel`, but not the `XenonGas`, though you can add storage and capture it if you use electric propulsion engines.

|Part|EnrichedUranium|DepletedFuels|
|:---|--------------:|------------:|
|MKS Nuclear Reactor (0.625m)|2|2|
|MKS Nuclear Reactor (1.25m)|22|22|
|MKS Nuclear Reactor (2.50m)|154|154|
|MKS Nuclear Reactor (3.75m)|450|450|
