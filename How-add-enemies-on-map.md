⚠️ Information actual for version 0.1 and above

### 1. Add enemy on map (via Event)

Each enemy in ABS system based on map **Event**.  
If Event have comment `<ABS:X>` on his active page - **it's enemy**  
Where X - ID of enemy from Database (Enemies)  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/EOM_ABSComment.png)

***

### 2. Activate or Deactivate ABS enemy

**ABS enemy active only if current Event page have <ABS:X> comment.**  
> If you want deactivate enemy, change event page to page without <ABS:X> comment.  
> If you want activate enemy, change event page to page with <ABS:X> comment.  


***

### 3. Dead enemy page (optional)  

You can create another page on Event for dead enemy state.  
_Unlike the Alpha ABS, in ABS Z it's optional_

Add ABS Parameter `<deadSwitch:X>`, where X - one of self switches: A, B, C, D  
Create another page in Event for selected self.switch and when enemy is died, self switch **will be turned ON**  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/EOM_EnemyDeadSwitchExample.png)

***

How configurate ABS enemies (about ABS Parameters) you can read [here](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Enemies-Settings).  

See also [Extended Hit Boxes](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Extended-Hit-Boxes)

