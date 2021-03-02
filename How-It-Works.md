These are the things u can do using fogger:
- Change where the fog starts and ends globally.
- Change where the fog starts and ends for every biome and world's y-level.

_Everything is configurable via use of config file._
First you'll need to run the mod at least once so the config file generates. Find the config folder in your Minecraft instance and search for file called fogger.cfg. Then open the file with any text-editor program like notepad.

### Global Fog
To have a custom fog setting that will work globally you'll need to find **"B:GlobalFog"** property and set it's value to true.

Then if wanted to edit the global fog range find and edit the **"D:DefaultWhereTheFogStarts"** and **"D:DefaultWhereTheFogEnds"** property. 

_Remember to include all the needed values and watch out for typos._

### Dependent Fog
Editing Dependent fogs requires use of **"S:FogDefinitions"** to first specify a shortcut that later can be used in **"S:MappedFogDefinitions"** list.
Simply use existing or specify new element in **"S:FogDefinitions"** list to reference them in **"S:MappedFogDefinitions"** list.
By using the **"S:MappedFogDefinitions"** list you're able to specify at what biome and at what y-level certain fog appears.

The syntax for **"S:MappedFogDefinitions"** is:
{ Mod/Vanilla:BiomeName } { Y-Level-Up } { **"S:FogDefinitions"** }

#As of for now the y-levels of same named biomes in list must be specified descending in order to make them work properly. This will be fixed soon.

## Note That
_#When the biome is not being defined in the list then **"D:DefaultWhereTheFogStarts"** and **"D:DefaultWhereTheFogEnds"** will be applied._

_#Make sure u're not defining a biome twice or more as this will slow down the mod as of for now._

_#It is recommended to not over specify biomes. Simply specify the biomes you're using in your current Minecraft instance. If u're not using BiomesO'Plenty biomes feel free to remove them._

_#For comparison vanilla fog values are 0.75 for fog to start and 1.00 for fog to end._