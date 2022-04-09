⚠️ Information actual for version 0.6 and above  
⚠️ Page is not complete yet...

***

⚠️ Examples you can find in **Demo Project**, map `uAPI` (ID 5)  🗺️ 

### ABS System

* uAPI.resumeABS();
* uAPI.pauseABS();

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

⚠️ Examples you can find in **Demo Project**, map `Exp` (ID 14)  🗺️ 

***