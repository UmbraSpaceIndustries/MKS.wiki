# WIP

### Proxy Logistics
**This is only a rough walkthrough and will be expanded/clarified at a later date**

The Proxy Logistics feature on the MKS Inflatable Storage Modules allows the transfer of resources between vessels without docking or otherwise connecting them as long as they are within 2,000 meters of each other, and landed. These transfers are done automatically by the mod, drawing from any Proxy logistics container in range bring itself to 1% capacity (2000 Units of space means a 20 units goal for the ILM to maintain). If enough resources does not exist in local ILMs, it will balance the units spreading existing resources evenly.

This feature allows for bases to be built near biome boundaries, with separated landed mining vessels transferring materials back to the base.  Small invisible solar powered rovers are handling the resource delivery in the background.  This can also be used for bases not using KAS/Flex-o-tubes or Kerbitrail Tubes to transfer resources between landed base vessels, including punchcards (using the specified antennas below).

For the feature to be active, each vessel must have an ILM storage container. Any resource stored in the ILMs will be available for transfer between matching resource tanks automatically. 
Note: matching ILM container types is not required, matching resource is. If you have an Agriculture/Mining ILM on one side, and a Life Support ILM on the other, you will still have automatic transfer of the only matching resource, Water. This means you will generally still want to match ILM types for full effectiveness.

Manual transfer of resources from one specific vessel to another isn't possible. But by transferring from the ILM storage to a storage tank on the vessel, you can pull extra resources onto a specific vessel from local ILM storage. As the ILM empties, it will draw from the other vessels in the area trying to maintain it's 1% minimum.

ILM modules will not draw from regular storage tanks or other resource storage on any vessels, if you wish to make a resource available for transfer, it needs to be in the ILM.

Currently (0.22.8) 2 of the stock antennas are capable of Proxy Logistics, the Comms DTS-M1 and Communotron 88-88. These function in the same way as the ILM storage containers, with the exception that they only transfer Punchcards. 

