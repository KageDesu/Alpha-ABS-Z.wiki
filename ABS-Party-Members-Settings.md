⚠️ Information actual for version 0.8.9 and above

ABS Party Member (next `ally`) - it's party member that will be controlled by AI, it can fight and moving on his own

# How setup ABS Party Member

In Alpha ABS Z all ABS party members parameters should be in Note section in block from `<ABS>` to `</ABS>`  

<img width="337" alt="abs party member Note settings" src="https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/fa2357d3-450d-46a8-9978-84086a1360d8">

If you want activate AI for party member and use all default parameters, just add `<ABS>` to Note  

⚠️ All parameters is optional, if parameter is not specified, used default value

**Examples**

Simple setup:  
```js
<ABS>
activateWhen:seeEnemy
bestTarget1:any
</ABS>
```

Complex setup:  
```js
<ABS>
activateWhen:seeEnemy|playerInDanger
bestTarget1:playerOpponent
bestTarget2:any
bestTargetGroup:further
supportInPriority:1
supportSkills:310 //Skill with ID 310 should be learned!
bestHelp1:lowHp
inBattleMoveData:2, 3, 3, 0
</ABS>
```


# ABS Parameters Table  

```js
// X - Number value
// Z - Only 1 or 0 value (True = 1, False = 0)
// S - Text value
// A - Script action
// E - Extended Value 
```

How use E type, read here: [Extended Value](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Extended-Values)

### Behaviour Group

---

### Main Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<viewRadius:E>` | on how many map cells sees ally | map cells count | 5
| `<returnRadius:E>` | how far can the ally move away from the player | map cells count | 8
| `<onDeath:A>` | script action, called when ally is die | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -

---

### Map Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<heavy:E>` | If 1 this ally can't be moved by `Impulse` skills | | 1

---

### Moving Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<approachMoveData:X, X, X>` | Ally approach settings (in battle) | Start range , Frequency, Speed | 3, 5, 4
| `<inBattleMoveData:X, X, X, Z>` | In battle moving settings | Min Dist to target, Frequency, Speed, Is Can make random move? | 1, 3, 3, 0
| `<noMoveInBattle:E>` | If 1 - ally can't moving during battle (always stay still during battle) |  | 0
| `<noApproach:E>` | If 1 - ally can't approach target during battle |  | 0

---

### Other Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<onSeeTarget: A>` | Script action, called when ally is see target and start's fight. Example `<onSeeTarget:ba_1>` ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AABZ_OnSeeTargetSA.gif)| [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `<onHit: A>` | Script action, called when ally get hitted (get health damage > 0) | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `<onDeathVar: X>` | +1 to this variable if this ally is die (0 - no any variable, no count) | Variable ID | 0
| `<turnAction: A>` | Script action, called every 1 second | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `<turnActionInBattle: A>` | Script action, called every 1 second when ally in battle (have a target) | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -

***
