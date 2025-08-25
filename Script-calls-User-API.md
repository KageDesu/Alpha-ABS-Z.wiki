⚠️ Information actual for version 0.9.2 and above  

***

⚠️ Examples you can find in **Demo Project**, map `uAPI` (ID 5)  🗺️ 

### ABS System

```csharp
uAPI.resumeABS();
uAPI.pauseABS();
```

```csharp
uAPI.scriptAction(ACTION, CHAR, DELAY);
```
> `ACTION` - [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Script-calls-User-API)  
> `CHAR` - null, $gamePlayer, event object or `this` (current Event) _(OPTIONAL)_  
> `DELAY` - delay before call in milliseconds _(OPTIONAL)_  

> _Example:_ play Balloon animation 1 above this Event after 100ms delay - `uAPI.scriptAction("ba_1", this, 100);`  
> _Example:_ turn ON self switch A for event 18 - `uAPI.scriptAction("ss_A_true_18");`  

```csharp
uAPI.playExtraAnimation(X, Y, FILENAME, SE, OX, OY);  // play extra animation in map point X, Y  
```
 Extra animation - it's animation implemented by image separated by frames   
 It's same as `<extraAnimation>` ABS Skill parameter, [read here for more details](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Skills-Settings)  

> _Example:_ `uAPI.playExtraAnimation(10, 10, "MeteorRain(19,3)", "Thunder8")`

### UI

```csharp
uAPI.editUI(); // starts UI editor scene
uAPI.showUI();
uAPI.hideUI();
uAPI.resetUserUISettings(); // reset all UI settings (changed via Editor or Script calls) to defaults (from Plugin Parameters)  
```

⚠️ UI Editor is not available after update 0.10.3  

### Skill Panel

```csharp
uAPI.setSkillToPanel(ID, SLOT_SYMBOL);
uAPI.setItemToPanel(ID, SLOT_SYMBOL);
```

> `ID` - it's skill or item ID from database  
> `SLOT_SYMBOL` - it's slot key (1,2 or E...)

>For remove item, use 0 instead ID  
> _Example:_ Remove any skill from Slot 5 `uAPI.setSkillToPanel(0, 5);`  

> For add item\skill in any empty skill slot, not use any SLOT_SYMBOL (keep empty)   
> _Example:_ Add item 10 in any empty slot `uAPI.setItemToPanel(10);`  


```csharp
uAPI.getSkillIdFromPanel(SLOT_SYMBOL);  //return skill or item ID from skill slot, or 0 if slot is empty
```

### Camera

```csharp
uAPI.enableMapScroll();
uAPI.disableMapScroll();
uAPI.resetMapScroll();  // reset camera to center
```

### Enemies

```csharp
uAPI.gainExpForEnemyDb( ENEMY_DB_ID, IS_SHOW_NOTIFY );  //get experience for enemy by his database ID
uAPI.gainExpForEnemyEv( EVENT_ID, IS_SHOW_NOTIFY );  //get experience for enemy by his Event ID on map (only for ABS events)  
```
> IS_SHOW_NOTIFY - show popUp? true or false  
> _Example:_ `uAPI.gainExpForEnemyDb(10, true);`

⚠️ Examples you can find in **Demo Project**, map `Exp` (ID 14)  🗺️ 

```csharp
uAPI.getEnemyByLabel( LABEL );  //return first Game_Event object from Map by matching label ABS parameter
uAPI.getEnemiesByLabel( LABEL );  //return all Game_Events objects (array) from Map by matching label ABS parameter
```

> _Example:_ `uAPI.getEnemyByLabel("boss");` // returns Game_Event object with enemy that have ABS parameter `<label: boss>`


```csharp
uAPI.resetHpForEnemy( MAP_ID, EVENT_ID );  //reset stored HP for Event ID on MAP_ID

// EVENT_ID can be 0 - then for all events on MAP_ID
// MAP_ID can be 0 - then for all events on all maps (complete reset)
```

> _Example:_ `uAPI.resetHpForEnemy(4);` // reset stored HP value for ALL enemies on map with ID 4

### Skills

```csharp
uAPI.lastUsedSkill();   //return last used skill database object
uAPI.lastSkillUser();  // return last skill user, Character object (Event or Game_Player)
uAPI.lastUsedSkillTarget();  // return last used skill target, Character object (Event or Game_Player)
```

⚠️ Example (in Demo project) -> **Skill 301** uses `<onHit:ce_4>` and call this script calls via **Common Event 4**  

### Pop Up's

You can show custom Pop Up's

```csharp
uAPI.showPopUpOnChar(CHAR_ID, STYLE_ID, VALUE, IS_TEXT); // Show Pop Up Above Map Character (Event)
```
> STYLE_ID - style ID from Plugin Parameters -> `Pop Up Settings` -> `Pop Up Tables`. Can be null (default style)  

<img width="242" alt="AABSZ_PopUpStyleId" src="https://user-images.githubusercontent.com/17162746/212770266-d8c9aa15-16d0-4ef1-abeb-aa471e47a753.png">

> IS_TEXT - show value as is, if IS_TEXT is true, in other case value will be [Extended value](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Extended-Values)  

> _Example:_ `uAPI.showPopUpOnChar(10, null, 'test', true)` // Show "Test" Pop Up above Event with ID 10

```csharp
uAPI.showPopUpOnMap(X, Y, STYLE_ID, VALUE, IS_TEXT); // Show Pop Up Above Map Cell (X, Y)
```

```csharp
uAPI.showPopUpOnScreen(X, Y, STYLE_ID, VALUE, IS_TEXT); // Show Pop Up On Screen (X, Y - in pixels)
```

### Other

```csharp
uAPI.gainExpForParty(VALUE); //gain experience for party with PopUp
```

```csharp
uAPI.gainGoldForParty(VALUE); //gain gold for party with PopUp
```

```csharp
uAPI.gainHpForBattler(CHAR_ID, VALUE, IS_CRIT); //change enemy or character HP with PopUp text
```
> _Example:_ `uAPI.gainHpForBattler(8, -10, false)`// decrease HP by 10 for Enemy (event 8) and show's PopUp text above

```csharp
uAPI.gainMpForBattler(CHAR_ID, VALUE, IS_CRIT); //change enemy or character MP with PopUp text
```

```csharp
uAPI.makePlayerDodge(IS_FORCE); //make player dodge action, if IS_FORCE `true` - without any check
```

> _Example:_ `uAPI.makePlayerDodge(false)`// make player dodge action when it's ready (and can perform it)  


⚠️ Examples you can find in Demo Project, map uAPI (ID 5) 🗺️


![AABSZ_uAPIPOPUP](https://user-images.githubusercontent.com/17162746/212769924-9a504b13-c0cc-4bcf-bcce-6fe55fa67098.gif)


***