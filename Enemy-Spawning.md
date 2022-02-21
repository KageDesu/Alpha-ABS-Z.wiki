⚠️ Information actual for version 0.5 and above

**Alpha ABS Z have embedded enemies spawning system**

## Required Settings

For using Spawning system you should set **Spawn Map ID** first in Plugin Parameters  

1. Create a map where you will store the ABS enemies (templates) for spawning

**PIC**

2. Add configurated ABS enemies on this map

3. Set Map ID to `Spawn Map ID` plugin parameter

**PIC**

4. Now you can use Spawning system


## Spawn Script Calls (Manual)

For spawning Enemies use script calls:

`uAPI.spawnEnemy(ID, X, Y)`  
`uAPI.spawnEnemy(ID, RegionID)`

Where:
> `ID` - event ID on template map **Spawn Map ID**  
> `ID, X, Y, RegionID` - all arguments is [Extended Values](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Extended-Values)

Example:
```csharp
uAPI.spawnEnemy(1, 10, 20); // Spawn Enemy Event with ID 1 on 10, 20 (map coordinates)
uAPI.spawnEnemy(4, 50); // Spawn Enemy Event with ID 4 in Region 50 (any free random map cell)
uAPI.spawnEnemy(10, [50, 60, 80]); // ... spawn in one of regions 50 or 60 or 80
uAPI.spawnEnemy("400|V", 100); // Spawn Enemy Event with ID from variable 400 in Region 100
```

⚠️ If the map cell is not valid (not passable), the enemy will not be spawned  
⚠️ If in the whole region not any valid map cell, the enemy will not be spawned

spawnEnemyForced

`uAPI.getLastSpawnedEnemy();` - return last spawned Enemy _(Game_Event object)_ or null  
`uAPI.isEnemyBeenSpawned();` - **returns true if enemy been spawned** after last spawn script called  

spawnEnemyAround
spawnEnemyAroundForced

spawnEnemyNearPlayer

## Spawn Event (Spawn Point)



## Map Encounters (Auto Spawn)

## Restricted Spawn Zones




