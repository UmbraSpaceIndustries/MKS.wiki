- [Distribution](#distribution)
  - [Warehouses](#warehouses)
  - [Rovers](#rovers)
- [Kolonization Bonuses](#kolonization-bonuses)

---

- [USI-LS](#usi-ls)
  - [Habitation](#habitation)
  - [Recycling](#recycling)
  - [Wear](#wear)
    - [Repair](#repair)

# Module Author Integration Notes

## Distribution

One of the main mechanics that USI-Colonization adds is it’s variety of disconnected distribution methods.  You’ll likely want to enable some or all of them in your parts if you want to fully support integration.

### Warehouses

### Rovers

## Kolonization Bonuses

Kolonization bonuses are benefits Kerbals get for having a colonization presence on or near a body for period of time.  It’s enabled by having them in a part with the FIXME module.  Note that not all crewable parts should have this module - just those intended for long-term presence on the planet/moon in question.

Example:
```
FIXME
```

## USI-LS

USI-LS is a separate mod, but it often gets considered with USI Colonization.  It adds three main mechanics to the game besides food production and consumption: Habitation, Recycling, and Wear.

### Habitation

USI-LS calculates default habitation based on seating capacity, and for many cases that’s enough. Further support should really only be for dedicated habitation parts.

Habitation can be affected in two ways:
- Habitation parts can add time directly.
- Recreation parts can add multipliers.

Examples of recreation parts include things like cupolas and food preparation areas, while actual living quarters should typically add time directly.

RoverDude’s guidance on habitation time:

> For dedicated hab parts (no other generators, etc.):
>   Kerbal Months should equal mass * 5
>   ReplacementParts = 100 * crew capacity + 100 * Kerbal Months.

Example (from the stock crewCabin):

```
MODULE
{
    name = ModuleHabitation
    KerbalMonths = 12.5
}
```

RoverDude’s guidance on habitation multipliers:

> For parts that act as hab multipliers (dedicated or bundled with other functions/converters),
> a multiplier equal to the tonnage works well.

Example (From the stock cupola):

````
MODULE
{
    name = ModuleHabitation
    KerbalMonths = 0
    HabMultiplier = 1.76
}
````

### Recycling

Recycling is a bit more complex of a mechanic.  It represents what percentage of your supplies a Kerbal can reuse - it can be something as simple as a CO2 scrubber, or it can be something as complex as an areoponics greenhouse support system.  (Note that the latter may also be able to generate supplies, as well as just recycle them.)  It’s important to keep in mind that supplies is more than just food: it includes air, water, food, and other disposables.  (Clothing, wrappers, etc.  Anything a Kerbal uses in day-to-day life in space.)

Recyclers have two things to worry about: Their percentage, and their crew capacity.  Crew capacity is different then seating capacity; it is the number of crew that this part can recycle (at 100%) for.  That may be higher or lower than the seating capacity.  The percentage is the amount they reduce the life support load by (for that crew capacity).

Resist the temptation to make all recyclers high-percentage.  A CO2 scrubbing part can be useful, and be a part of good gameplay.

RoverDude’s guidance on recyclers:

> For recyclers, their percentage should be mass / crew capcity (i.e. the UKS Pioneer Module at 3.75t = 75%) at crew capacity 5.  Increasing crew cap should result in an increase in mass. i.e. a 12-crew recycler that weighs 7.5 tons should have a recycler percentage equal to 7.5 / 12 = 62.5%
>
> Recyclers require (per crew capacity) 0.2 EC and 0.000002 ReplacementParts with a cap of 75%.
>
> If water is used as an input (0.0002 per crew capacity) the cap can be extended to 90%

Example (From Stock Science Lab):

```
MODULE
{
    name = ModuleLifeSupport
}

RESOURCE
{
    name = ReplacementParts
    amount = 200
    maxAmount = 200
}

MODULE
{
    name = ModuleLifeSupportRecycler
    CrewCapacity = 5
    RecyclePercent = .7
    ConverterName = Life Support
    tag = Life Support
    StartActionName = Start Life Support
    StopActionName = Stop Life Support

    INPUT_RESOURCE
    {
        ResourceName = ElectricCharge
        Ratio = 1
    }
}
```

### Wear

Wear as a mechanic can largely be ignored by part makers - Roverdude includes a MM file that adds the required modules and resources to anything with seats.  The basic idea is that parts wear out over time (losing effectiveness), and need to be repaired.  If you want to add this yourself, you need to add the `USI_ModuleFieldRepair` module, the `ModuleLifeSupport` module (if the part has seats of some kind), and storage for the invisible resource `ReplacementParts`.  Usually that’s 100 per seat, or 500 per command chair.

Note that repairs only occur in the presence of a Kerbal Engineer.

Example (From Stock Cupola):
```
MODULE
{
    name = ModuleLifeSupport
}

RESOURCE
{
    name = ReplacementParts
    amount = 100
    maxAmount = 100
}

MODULE
{
    name = USI_ModuleFieldRepair
}
```

#### Repair

Repairs can either be done by an Engineer on EVA, or automatically by an Engineer in a workshop.  These workshops are usually compatible with Extraplanetary Launchpads or OSE Workshops.

Example:
```
MODULE
{
    name = ModuleAutoRepairer
}
```
