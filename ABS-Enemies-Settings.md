⚠️ Information actual for version 0.10.2 and above

If you don't know how add enemy on map, read [this](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Skills) first  

# ABS Parameters Table  

```js
// X - Number value
// Z - Only 1 or 0 value (True = 1, False = 0)
// S - Text value
// A - Script action
// E - Extended Value 
```

How use E type, read here: [Extended Value](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Extended-Values)

### Main Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<viewRadius:E>` | on how many map cells sees enemy | map cells count | 5
| `<returnRadius:E>` | how far can the enemy move away from the place where the battle begins | map cells count | 12
| `<onDeath:A>` | script action, called when enemy is die | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `<noPassVisionRegions:X,...>` | regions ID through which this enemy will not see ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AABSZ_VisionRestrictionForEnemies.png) | region ID's separated by comma | -
| `<noPassVisionTerrains:X,...>` | terraing TAGS through which this enemy will not see | terrains Tag's separated by comma (1-7) | -
| `<tVisor:X>` | see [Enemy Vision](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Enemy-Vision) | 0
| `<sideVisor:X>` | see [Enemy Vision](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Enemy-Vision) | 0
| `<notAgressive:Z>` | the enemy will not attack anyone until he himself is attacked, by default is 0 (attack as see) | - | 0
| `<activeOutOfScreen:Z>` | process the logic of the enemy AI if it is off-screen. | - | 0

### Map Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<shatterEffect:Z>` | Is play sprite shatter effect when enemy is die? ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AEP_Shatter.gif) | | 1
| `<eraseOnDead:Z>` | Erase Event when enemy is die? Only if NOT HAVE deadSwitch | | 1
| `<deadSwitch:S>` | Will turn ON this self.switch when enemy is die | A, B, C, D | -
| `<weaponMotionType:X>` | [Weapon Motion Type](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Weapons-Motions) for skills with Weapon Motions. 0 - nothing ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/ABSZ_WeapMotionForEnemies.gif)| - | 0
| `<lootDropOnDeath:Z>` | Auto Loot (from Database `Drop Items` and `Gold`) Drop on Death (require [Extended Loot](https://kdworkshop.net/plugins/extended-loot/) plugin) ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AABSZ_AutoVisualDrop.gif) ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AABSZ_AutoVisualDropItems.png) | | 1
| `<heavy:E>` | If 1 this enemy can't be moved by `Impulse` skills | | 0
| `<bonusOnDeadIds:X,...>` | [After death bonuses](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Enemies-after-death-bonuses-(flying-bonuses)) | Bonuses IDs | -


### Visual Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<UIInfo:Z>` | Is show portrait UI when enemy is under cursor? ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AEP_UIInfo.png) | | 1
| `<UIInfoStyle:S>` | Enemy Info Style Name | [Guide](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Enemy-Info-(UI)) | default
| `<faceName:S>` | image name for portrait UI | image name from img\faces  | -
| `<faceIndex:X>` | face index on face image for portrait UI |   | 0
| `<miniHpGaugeStyle:S>` | Enemy map HP gauge style | Style ID defined in Plugin Parameter ![2022-04-09_18-36-06](https://user-images.githubusercontent.com/17162746/162580916-3c71022a-3b25-4c01-9f42-a833b0f6070a.png) | -
| `<miniHPGaugeOffset:X, X>` | Map HP gauge extra offset | in pixels | 0, 0
| `<damagePopUpYOffset:X>` | Damage popup offset by Y (negative value -> higher above enemy head), 0 - default value | in pixels | 0

### Animation Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<hitAnimationId:X>` | hit animation on character when enemy attacks ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AEP_hitAnimation.gif) | Animation ID | 1


### Moving Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<approachMoveData:X, X, X>` | Enemy approach settings (in battle) | Start range , Frequency, Speed | 3, 5, 4
| `<inBattleMoveData:X, X, X, Z>` | In battle moving settings | Min Dist to target, Frequency, Speed, Is Can make random move? | 1, 3, 3, 0
| `<noMoveInBattle:E>` | If 1 - enemy can't moving during battle (always stay still during battle) |  | 0
| `<noApproach:E>` | If 1 - enemy can't approach target during battle (will moving only as Event moving type configurated) |  | 0
| `<teleportDistIn:E>` | See [Enemy teleport ability settings](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Enemies-Teleport-Ability) |  | 0
| `<smartPathRefreshTime:X>` | Delay between move path calculations. If the enemy is slower, it is recommended to set a large value, if it is faster | frames | 20

### Other Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<onSeeTarget: A>` | Script action, called when enemy is see target and start's fight. Example `<onSeeTarget:ba_1>` ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AABZ_OnSeeTargetSA.gif)| [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `<expVar: X>` | For killing this enemy, experience will be given from this variable _(0 - from database EXP enemy parameter)_ | Variable ID | 0
| `<autoExp: Z>` | If 1 - player will receive exp automatically after kill this enemy. ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AABZ_AutoExp.gif) |  | 1
| `<onHit: A>` | Script action, called when enemy get hitted (get health damage > 0) | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `<teamId: E>` | Enemies with different team ID's will fight each other. **Player party Team Id always is 0** ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AABSZ_TeamId.gif) | | 1
| `<onDeathVar: X>` | +1 to this variable if this enemy is die (0 - no any variable, no count) | Variable ID | 0
| `<label: S>` | label for quick pick (for script calls) this enemy on map via [uAPI script calls](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Script-calls-User-API#enemies) | Any single word (without spaces) | -
| `<turnAction: A>` | Script action, called every 1 second | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `<turnActionInBattle: A>` | Script action, called every 1 second when enemy in battle (have a target) | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `<saveHp: Z>` | If 1 - stores enemy HP value when leave the map and restores when returns to this map. Not works for spawned enemies. |  | 0

# How configurate Enemy  

## Database

> Not one of the ABS parameter is not required, you can create enemy with empty Note. 
> In this case all parameters will be setted automatically with default values.

Puts ABS parameters in enemy **Note** section in `<ABS>` and `</ABS>` block  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AEP_Database.png)

_Example:_
```js
<ABS>
hitAnimationId:136
faceName:monster
faceIndex:2
</ABS>
```

## Event

You can write ABS parameters directly in event for create unique enemy instances. Parameters in event will override database parameters and take effect only on this enemy event on map.

Puts ABS parameters separated, each in `<>` as comments in Enemy Event page (below `<ABS:X>`)  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AEP_Event.png)

_Example:_
```js
<ABS:10>
<shatterEffect:0>
<hitAnimationId:136>
```

## Plugin Command  

⚠️ Available only for RPG Maker MZ

1) Add `<ABS:X>` comment (see [How add enemy on map](https://github.com/KageDesu/Alpha-ABS-Z/wiki/How-add-enemies-on-map#1-add-enemy-on-map-via-event))
2) Add plugin command `ABS Enemy Configurate` and setup enemy  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AEP_PluginCommand.png)

***
