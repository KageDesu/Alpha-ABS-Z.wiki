⚠️ Information actual for version 0.4 and above

Alpha ABS Z (since version 0.4) supports **Map Inventory plugin**

# Requirements

[Map Inventory plugin](https://kdworkshop.net/plugins/map-inventory/) version 2.0 and above  

# Work note's

## Using ABS items on Map

**ABS item - item with Note** `<ABS>`  
More info about ABS Items: [ABS Skill](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Skills) (same as skills)  
You can use ABS items from Map Inventory **with next rules**:

> If ABS system is Active, as ABS item  
  
> If ABS system if OFF:  
>> If item have parameter `<hideOutsideABS:1>` - you can't use item  
>> If item have parameter `<hideOutsideABS:0>` (default) - as default RPG Maker item   

_All items without `<ABS>` note's (not ABS items) always uses from Inventory as default RPG maker items_  


## Dragging ABS items to skill panel

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AABSZ_MIPatch.gif)

You can drag `ABS Item` to skill panel from Map Inventory  

**Requirements:** Map Inventory PRO plugin version 2.0 and above

⚠️ For activate dragging option in Map Inventory, you should turn ON at least one of this **plugin parameters**:
> Allow HotItem?  
> Allow Items Throw Out?


