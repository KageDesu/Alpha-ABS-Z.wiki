⚠️ Information actual for version 0.7.5 and above

You can use special script calls inside Event (Common Event).

## How call extra commands

This commands called via Script event command.  

![AABSZ_interpreterHow](https://user-images.githubusercontent.com/17162746/184870351-f7d70a93-4aa1-4c64-9686-b7a07c5d25b1.png)

Example:

![AABSZ_interpreterExample](https://user-images.githubusercontent.com/17162746/184870371-ac32957b-2993-48ba-8c6a-da07d8713c92.png)


## Commands list ABS only events

| Command | Description | Returns
| --- | --- | --- |
|`this.aaBattler()`| returns Game_Battler object of this ABS event | Game_Battler
|`this.aaGainExp()`| Get exp from this ABS enemy and gain to Player | -
|`this.aaChangeAIParam(paramName, value)`| Change this ABS event [AI parameter](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Enemies-Settings), paramName should be in quotes | -

## Commands list Any event

| Command | Description | Returns
| --- | --- | --- |
|`this.aaEvent()`| returns Game_Event object of this event | Game_Event 
|`this.aaExecuteSAction(action)` | call [SAction](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)), action should be in quotes | -


## Examples 

```csharp
this.aaExecuteSAction("ba_1"); // play balloon animation #1 for this event
this.aaChangeAIParam("viewRadius", 8); // change viewRadius parameter for this event (enemy) to 8
this.aaBattler().gainHp(100); // gain this event (enemy) 100 HP
```