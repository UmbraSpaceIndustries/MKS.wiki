_The following information is drawn from the source code and comments for v0.22.4._

Each crew member’s value is half their **level** times the value of their **profession**. If a
crew member’s level is zero, it is counted as 0.1. The profession value for an Engineer
is 1.5; Scientist is 1.0; and Pilot is 0.5. Therefore crew member values can vary from
0.05 (a level 0 pilot) to 3.75 (a level 5 engineer).

The crew’s value is the sum of each member’s value multiplied by their **happiness**,
which is the ratio of living spaces to crew size. Each MKS habitat dome has two living
spaces and each OKS habitat ring has ten living spaces. Happiness has a minimum of
0.5 and a maximum of 1.5.

The ratio of **workspaces** to crew members (up to a maximum 3) is multiplied by the
crew value to determine the amount of work that the crew can do. Each regular-size
module has one workspace; each large workshop has five workspaces; each MKS
dedicated workspace module has two workspaces, and each OKS dedicated workspace
module has four workspaces.

Efficiency equals the amount of work divided by the number of **active converters on modules**.
For example, if your PDU is generating electricity, C3 is creating punchcards, Kerbitat is 
composting and your Aeroponics is running the air purifier and greenhouse, that is a total of 5 
active converters.  Efficiency is always zero for uncrewed ships; for crewed ships, efficiency 
has a minimum of 25% and a maximum of 250%.

Efficiency for Kerbitats and Aeroponics Modules is further modified by the number of
deployed **inflatable** habitat modules and inflatable agricultural modules, respectively.
Each inflatable module beyond the first increases efficiency by 100%. Without any
inflatable modules, efficiency will equal the minimum of 25%.

The module’s efficiency is displayed as “Efficiency % [numCrewInModule
k/numWorkspaces s/numModules m/crewValue c].” 