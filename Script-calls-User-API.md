⚠️ Information actual for version 0.8 and above  
⚠️ Page is not complete yet...

***

⚠️ Examples you can find in **Demo Project**, map `uAPI` (ID 5)  🗺️ 

### ABS System

* uAPI.resumeABS();
* uAPI.pauseABS();

* uAPI.scriptAction(ACTION, CHAR, DELAY);
> `ACTION` - [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Script-calls-User-API)  
> `CHAR` - null, $gamePlayer, event object or `this` (current Event) _(OPTIONAL)_  
> `DELAY` - delay before call in milliseconds _(OPTIONAL)_  

> _Example:_ play Balloon animation 1 above this Event after 100ms delay - `uAPI.scriptAction("ba_1", this, 100);`  
> _Example:_ turn ON self switch A for event 18 - `uAPI.scriptAction("ss_A_true_18");`  


### UI

* uAPI.editUI(); _- starts UI editor scene_
* uAPI.showUI();
* uAPI.hideUI();
* uAPI.resetUserUISettings(); - _reset all UI settings (changed via Editor or Script calls) to defaults (from Plugin Parameters)_  

### Skill Panel

* uAPI.setSkillToPanel(ID, SLOT_SYMBOL);
* uAPI.setItemToPanel(ID, SLOT_SYMBOL);

> `ID` - it's skill or item ID from database  
> `SLOT_SYMBOL` - it's slot key (1,2 or E...)

>For remove item, use 0 instead ID  
> _Example:_ Remove any skill from Slot 5 `uAPI.setSkillToPanel(0, 5);`  

> For add item\skill in any empty skill slot, not use any SLOT_SYMBOL (keep empty)   
> _Example:_ Add item 10 in any empty slot `uAPI.setItemToPanel(10);`  



* uAPI.getSkillIdFromPanel(SLOT_SYMBOL);  
_- return skill or item ID from skill slot, or 0 if slot is empty_

### Camera

* uAPI.enableMapScroll();
* uAPI.disableMapScroll();
* uAPI.resetMapScroll(); _- reset camera to center_

### Enemies

* uAPI.gainExpForEnemyDb( ENEMY_DB_ID, IS_SHOW_NOTIFY );  
_- get experience for enemy by his database ID_  

* uAPI.gainExpForEnemyEv( EVENT_ID, IS_SHOW_NOTIFY );  
_- get experience for enemy by his Event ID on map (only for ABS events)_  

> IS_SHOW_NOTIFY - show popUp? true or false  
> _Example:_ `uAPI.gainExpForEnemyDb(10, true);`

* uAPI.getEnemyByLabel( LABEL );  
_- return first Game_Event object from Map by matching label ABS parameter_

* uAPI.getEnemiesByLabel( LABEL );  
_- return all Game_Events objects (array) from Map by matching label ABS parameter_

> _Example:_ `uAPI.getEnemyByLabel("boss");` // returns Game_Event object with enemy that have ABS parameter `<label: boss>`

* uAPI.gainHpForBattler(CHAR_ID, VALUE, IS_CRIT);
_- change enemy or character HP with PopUp text_

> _Example:_ `uAPI.gainHpForBattler(8, -10, false)`// decrease HP by 10 for Enemy (event 8) and show's PopUp text above

⚠️ Examples you can find in **Demo Project**, map `Exp` (ID 14)  🗺️ 

### Skills

* uAPI.lastUsedSkill();   
_- return last used skill database object_  

* uAPI.lastSkillUser();   
_- return last skill user, Character object (Event or Game_Player)_  

* uAPI.lastUsedSkillTarget();  
_- return last used skill target, Character object (Event or Game_Player)_  

⚠️ Example (in Demo project) -> **Skill 301** uses `<onHit:ce_4>` and call this script calls via **Common Event 4**  

***