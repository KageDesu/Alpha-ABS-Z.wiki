⚠️ Information actual for version 0.8.7 and above

<img width="322" alt="AABSZ_VisionTypes" src="https://user-images.githubusercontent.com/17162746/212768644-88aeb5a2-d244-4da0-a32b-5c37bbc6e334.png">

**You can set triangle zone vision for any enemy**  
It's allow you create a stealth gameplay elements in your game.

### 1. How set triangle zone vision  

Use ABS parameter `<tVisor:X>`, where X - triangle base length * 2  
For triangle straight length using ABS parameter `<viewRadius:X>`  

![](https://github.com/KageDesu/TestRepo/blob/master/1170/2020-02-21_17-28-02.png)

### 2. Addition spot (peripheral vision)  

With `<tVisor:X>`, you can add ABS parameter `<sideVisor:1>` - it's adding peripheral vision to enemy  

![](https://github.com/KageDesu/TestRepo/blob/master/1170/2020-02-21_17-29-46.png)

### 3. How see enemy visors in game  

Use script call: `uAPI.drawEnemyVisors(true|false)` - for activate or deactivate enemy vision drawing on map

Example: `uAPI.drawEnemyVisors(true);`

