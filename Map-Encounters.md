⚠️ Information actual for version 0.8.5 and above

⚠️ For version 0.11 and above, check [extension guide](https://gist.github.com/KageDesu/f34e06bae239e333397b6294dd7b2fc6)

---

![EncountersMz2](https://user-images.githubusercontent.com/17162746/194951690-cb858f67-7add-4de5-bc93-99c451d44ce1.gif)

You can spawn enemies using default RPG Maker Map Encounters

![2022-10-10_22-04-39](https://user-images.githubusercontent.com/17162746/194935926-46d6c370-16ff-40c0-a5e9-8bcd08ab426c.png)

⚡ You should have **Spawn Map**, see [Enemy Spaning](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Enemy-Spawning) for more information.  

⚡ Alpha ABS Z Demo project have map with example of implementing and control Map Encounters  

### Prepare Map for activate ABS Encounters

Add next lines to **Map Note** section:
```csharp
<AAENC>
animation:X
radius:Y
absOnly:Z
</AAENC>
```
Where:  
- `animation` - animation played when enemy spawned, X - animation ID from database or 0 (no any animation)  
- `radius` - the radius in which enemies will appear around the player on map if region is not specified  
- `absOnly` - 1 disable Encounters when ABS system is disabled. 0 - if ABS system is disabled encounters still will work but as usual (call default battle scene instead)  

### Add Encounters Troops

![](https://github.com/KageDesu/TestRepo/raw/master/2019-11-07_14-17-57.png)

⚠️ Troop number - is a enemy **event ID** on Spawn Map.
For example: if you select troop #6, ABS event with ID 6 from spawn map will be spawned

![](https://github.com/KageDesu/TestRepo/raw/master/2019-11-07_14-18-27.png)

If you set Range to Entire Map, enemies will be spawned anywhere on map (around the player within `radius` parameter)  

If you set Range to Specify By Region ID, enemies will spawned only on this region, **and encounter steps will be counted for this troop only when the player on same region.**

⚠️ The enemy may not be spawned if the point on the map is not valid (some obstacle, player, event, etc.), but the Encounter counter will be reseted

### Ways to control Map Encounters

- You can `Disable` or `Enable` Encounter on map with Event Command - **Change Encounter** _(3 page, System settings tab)_
![2022-10-10_22-15-09](https://user-images.githubusercontent.com/17162746/194937290-73124650-d69b-4adb-884b-326270aa58d4.png)

- You can use Party Abilities - `Encounter Half`, `Encounter None` _(Traits, Other tab)_  
![](https://github.com/KageDesu/TestRepo/raw/master/2019-11-07_14-12-39.png)

- You can get spawned enemies count (by map encounters) - `uAPI.getSpawnedByEncountersCount()`

---

