⚠️ Information actual for version 0.8 and above

⚠️ For version 0.11 and above, check [extension guide](https://gist.github.com/KageDesu/bdea485c9b2c9b967d4c4ce8284061a4)

You can create and configurate spawn point that will be spawn enemies depends on own settings  

By spawn point can be any Event (ABS enemies too)  

⚡ You should have **Spawn Map**, see [Enemy Spaning](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Enemy-Spawning) for more information.  

## Create Spawn Point

1. Open Plugin Parameters -> Enemy settings group -> **Spawn Points**
2. Create new Spawn Point, setup it and give unique **ID**  

![SpawnPointPP](https://user-images.githubusercontent.com/17162746/180622275-2357a689-e098-414a-8ccc-defa57edcb01.png)

## Add Spawn Point to Map (to any Event)  

Add comment `<absSpawnPoint:ID>` to Event page  

Where:
`ID` - Spawn Point ID from Plugin Parameters  

⚠️ Spawn Point only works when Event on Page with <absSpawnPoint> comment. 

## Examples

⚠️ Examples you can find in Demo Project, map **SpawnPoints** (ID 37) 🗺️

![spawnPointDemoMap](https://user-images.githubusercontent.com/17162746/180621986-b2e5fdbc-d59e-4a29-bea5-d5ad91b38b73.png)

---

## Extra Script Calls

* `uAPI.getLastSpawnedEnemy();` - return last spawned Enemy (Game_Event object) or null
* `uAPI.getSpawnPointSpawnedEnemies(EVENT_ID);` - return all spawned Enemies (Game_Event objects array) by Spawn Point in Event with EVENT_ID  
* `uAPI.getSpawnPointSpawnedTotal(EVENT_ID);` - return spawned Enemies count (total)  
* `uAPI.getSpawnPointSpawnedAlive(EVENT_ID);` - return spawned alive (right now) Enemies count  
 