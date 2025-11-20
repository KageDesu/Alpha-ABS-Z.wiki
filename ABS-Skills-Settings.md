⚠️ Information actual for version 0.11.2 and above

If you don't know how create ABS skill - read [this](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Skills) first  

***

# ABS Parameters Table  


> X - Number value  
> Z - Only 1 or 0 value (True = 1, False = 0)  
> S - Text value  
> A - [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction))  
> E - [Extended Value](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Extended-Values)  


### Base Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `radius:E` | skill effect zone radius in map cells. _Minimum value is 1._ After version 0.10 values can be decimal, like 0.25 | map cells count | 1
| `range:E` | max distance for skill, 0 - effect on self, 1 - effect on facing target (for melee) | map cells count | 1
| `direction:X` | 0 - facing direction, 1 - point position (mouse click position), 2 - point direction (mouse click direction) | can be three values: 0, 1, 2 | 0
| `speed:E` | effect apply speed (fly to target speed), 0 - skill will be applied instantly, more 0 - for skill will be created projectile on map (vector) | fly speed value, more - faster | 0

### Main Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `friendlyEffect:Z` | if 1 - skill effect can be applied on allies (for create healing, buff or friendlyfire skills) | - | 0
| `opponentsEffect:Z` | if 1 - skill effect can be applied on enemies | - | 1
| `reloadTime:E or S` | skill reload (cooldown) time after using. ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_reloadTime.png) See examples below | Can be value in seconds or formula | 0
| `targetLimit:E` | Max targets that skill can damage at same time. 0 - no limits. | Number [E](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Extended-Values) | 0
| `targetLimitType:E` | If `targetLimit` > 0, you can specify target selecting priority | 0 - random, 1 - nearest, 2 - far. [E](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Extended-Values)| 0
| `repeat:E` | Action repeat times ![AABSZ_RepeatSkills](https://user-images.githubusercontent.com/17162746/184886704-ac861662-f759-4f81-944e-253025f2f12f.gif) | - | 1
| `repeatOnUse:E` | Action repeat at start (using) times ![AABSZ_RepeatOnUse](https://user-images.githubusercontent.com/17162746/191834301-d1762e1d-c58b-4c2b-a229-9c1813288fd7.gif) | - | 1
| `repeatDelay:E` | delay between action repeats, if `repeat` > 1 | Milliseconds | 120
| `usableIfState:E` | This skill available only if user affected by (have) State X | State ID | 0
| `usableIfTargetState:E` | This skill take effect only on target affected by (have) State X | State ID | 0
| `impulse:E` | Knockback character, where X - power. ![AABSZ_ImpulseType1](https://user-images.githubusercontent.com/17162746/201762648-186513a9-bc68-4e35-891d-4a746a8d7657.gif) | map cells count | 0
| `impulseRandom:Z` | If 1 - knockback in random direction | - | 0
| `impulseJump:Z` | If 1 - character will jump on knockback instead of moving ![AABSZ_ImpulseType2](https://user-images.githubusercontent.com/17162746/201763193-f0db784b-61da-440c-aec1-66ca2cd7b3bf.gif) | - | 0
| `impulseReversed:Z` | If 1 - reversed impulse, bring enemy closer to you. Uses with impulse:X > 0 | - | 0
| `pierce:E` | Pierce targets, only for projectile skills ![AABZ_Pierce](https://user-images.githubusercontent.com/17162746/201763266-1ae05aa5-b4bb-4b3a-99ef-b41dda3e12d1.gif) | max targets count | 0
| `pierceContinues:Z` | If 1 - pierce same targets if projectile still in target ![AABZ_ContinuesPierce](https://user-images.githubusercontent.com/17162746/201763291-8cac89a1-2529-4b88-bb48-91f67e5d8cc8.gif) | - | 0
| `explosive:E` | Extra damage in X radius area ![AABSZ_explosiveBase](https://user-images.githubusercontent.com/17162746/212772502-ac799812-9406-4cc6-9e42-008a9bb93c85.gif) | - | 0
| `explosiveDmgKoef:E` | Damage coefficient from Skill damage, 1 - 100%, 0.5 - 50% | From 0 to 1 | 1
| `explosiveDmgSkill:E` | Execute another ABS Skill on each target in affected area | Skill ID | 0
| `multiProjectile:E` | Starts multiple projectiles. 1 - In 4 directions, 2 - In diagonal, 3 - 8 directions. 4 - custom directions from `customProjDirs` | 1,2,3,4 | 0
| `customProjDirs:X,X,...` | Custom directions for multiple projectile (See above). ![customProjDirs](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/49b5581e-e8da-4825-8ed8-965e288aa17b). Example: ![customProjDirs_absParam](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/ec895d54-7ac7-4bcb-aaf8-22324582acd2) | 1,2,3,4,6,7,8,9 | -
| `fixProjWithCharDir:Z` | If 1 - fix multiple projectile direction with character direction ![fixProjWithCharDir](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/ae31ccaf-2e96-40ea-9ff1-111ac5f7204d) | - | 1
| `homingProjectile:Z` | Only for projectiles. If 1 - projectile will follow target ![AABSZ_HomingProjectile](https://user-images.githubusercontent.com/17162746/212772868-8474d8e5-1a20-41dc-bcdc-0b184a56dd5a.gif) | - | 0
| `swing:Z` | If 1 - damage multiple enemies by one hit. ⚠️ For melee skills only (`radius` <= 0). ![SwingSkill](https://user-images.githubusercontent.com/17162746/225476202-290a81bb-cf84-4947-a997-1c793314f1f6.gif) |  | 0
| `swingKoef:E` | Swing damage coefficient from Skill damage, 1 - 100%, 0.5 - 50% | From 0 to 1 | 1
| `teleport:Z` | If 1 - skill will teleport user to target point ![TeleportSkill](https://user-images.githubusercontent.com/17162746/225476807-84180ae4-c3f0-430a-b02a-3394f1ded262.gif) |  | 0
| `teleportInAnim:X` | Teleport start animation (in start point) | Animation ID | 0
| `teleportOutAnim:X` | Teleport end animation (in destination point) | Animation ID | 0
| `castingTime:E` | Skill casting (preparing) time. 0 - not casting. Casting progress gauge is [NUI](https://docs.google.com/document/d/15pIz7yUdYbrH57V_URLJZ3miGs01BwuH0uGYOgNLx3w/edit#heading=h.4rs52h26kxwx) element and can be modified by editing `data\AABSZ\NUI_PlayerCastingProgressBar.json` file. | In seconds | 0
| `castingAnimation:S` | [Optional] AnimaX casting animation (will be looped) | AnimaX Action Name | ""
| `castingDelayWhenHit:X` | Add extra casting time if the character is damaged during the process | In seconds | 0
| `castingStopWhenHit:Z` | If 1 - Abort casting if the character is damaged during the process | - | 0
| `onCastingStartCE:X` | Common Event called when start casting | Common Event ID | 0
| `onCastingCompletedCE:X` | Common Event called when complete casting | Common Event ID | 0
| `onCastingAbortedCE:X` | Common Event called when abort casting) | Common Event ID | 0
| `castingRotation:Z` | Only for player. If 1 - player will rotate toward cursor while casting | - | 1
| `castingSE:S` | Casting start sound. Not looped. Automatically stops if casting is aborted (or finished) | SE file name | ""

Examples for `reloadTime`:
```js
reloadTime: 4 \\ 4 seconds reload after skill using
reloadTime: this.agi - this.hp / 10 \\ reload time calculated by formula (result in seconds)
```

Examples for `multiProjectile`:

`<multiProjectile:1>`  
![AABSZ_MultiProj1](https://user-images.githubusercontent.com/17162746/212773151-19700a36-2a0f-4ef4-a44f-d2174f3c8457.gif)  

`<multiProjectile:2>`  
![AABSZ_MultiProj2](https://user-images.githubusercontent.com/17162746/212773147-69a161f1-e8be-4c3e-bfca-612fd37cd84c.gif)  

`<multiProjectile:3>`  
![AABSZ_MultiProj3](https://user-images.githubusercontent.com/17162746/212773076-2a0f2b6a-258e-4c2a-8058-5b7139f3dc34.gif)  
  

***


### Map Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `z:X` | Z (height) parameter uses by Projectile skills. If **2 or less** skill will hit characters with `below character` priority. **If 3** - will hit characters with `same as character` priority. **If 4** - will hit `above character` priority | 1,2,3,4 | 3
| `selectZone:Z` | If 1 - player can select skill damage zone on map ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_Selector.gif) and `range` should be > 0 | - | 0
| `selectorColor:S` | Select zone color for this skill | HEX color | #bf9324
| `selectorImg:S` | Select zone image for this skill ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_RadiusSelectImage(Selector).png). _Can be empty, then will be colored (selectorColor) square_ ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AABSZ_NoSelectorImage.png) | filename from Pictures folder | -
| `selectorOpacity:X` | Select zone image opacity level | 0 - 255 | 220
| `skillImg:S` | Image for projectiles skills ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_SkillImage.png). File naming rules see below.  | file name from Pictures folder | -
| `noRotationImage:Z` | Set 1 for disable projectile skill image rotation (facing fly direction) | - | 0
| `hitOffset:X` | Hit box size for projectile skill image | in pixels | 28
| `hitAnimationId:E` | Extra skill hit animation on map, if > 0 replace `Animation` from Database ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_HitAnimationDBReplace.png). Use this if you want that skill have different animation on map and in default battle | Animation ID | 0
| `noContact:Z` | For projectile skills. if 1 - skill executed always (like when range is out) ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_NoContact_1.gif), if 0 - only when reach target (point) ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_NoContact_0.gif) | - | 0
| `animationOnMap:Z` | If 1 - animation will playing **always on map**, if 0 - depends on skill target (map or character) | - | 0
| `noPassRegions:X,X,...` | **Not pass** map `regions ID` (separated by comma) for this skill | 1-255 | -
| `noPassTerrains:X,X,...` | **Not pass** map `terrain tags` (separated by comma) for this skill | 0-7 | -
| `weaponMotion:Z` | Is should play [weapon motion](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Weapons-Motions) when use? ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/ABSZ_WeapMotion.gif) | - | 0
| `weaponMotionType:X` | Weapon motion type ID, see [Weapon Motions](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Weapons-Motions). 0 - weapon in hands. Works only with `weaponMotion:1` | ID | 0
| `animaXPriority:X` | See [Weapon Motions](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Weapons-Motions). 1 - priority. 0 - not priority. 2 - both animations | 0, 1, 2 | 1
| `extraAnimation:S` | Extra animation filename. ![AABSZ_ExtraAnimation](https://user-images.githubusercontent.com/17162746/194939853-42f75f28-bd7a-42f6-a745-48df720c9de8.gif) File naming rules same as for `<skillImg>` | file name from Pictures folder | -
| `extraAnimationOX:X` | Extra animation offset by X | in pixels | 0
| `extraAnimationOY:X` | Extra animation offset by Y | in pixels | 0
| `extraAnimationSE:S` | Extra animtion sound effect | SE filename | -
| `keepOutScreen:Z` | If 1 - projectile will continue fly when out of screen | - | 0
| `extraHurtbox:T,DX,DY,W(R),H` | Extra collider to the skill effect area. T can be `c` or `b` | - | 0

#### Extra Hurboxes

You can add up to 4 extra hurtboxes per skill (`extraHurtbox2`, `extraHurtbox3`, `extraHurtbox4`)

Example:
```plaintext
extraHurtbox:c,-2,-2,1  (circle, with radius 1 and offset X = -2, Y = -2)
extraHurtbox2:b,0,0,2,2 (box, 2x2)
extraHurtbox3:b,3,3,2,2 (box, 2x2 and offset X = 3, Y = 3)
```
Skill example:
```plaintext
<ABS>
radius:2
range:0
direction:0
noContact:1
speed:0
reloadTime:4
hideOutsideABS:1
animationOnMap:1
impulse:1
extraHurtbox:c,-2,-2,1
extraHurtbox2:c,2,-2,1
extraHurtbox3:c,-2,2,1
extraHurtbox4:c,2,2,1
</ABS>
```
![skill_colliders_extra](https://github.com/user-attachments/assets/9c999181-8a44-44ac-8e84-5185f9e37092)



#### Projectile skill and Extra animations image filename rule

Example: `firebullet(3,5).png`

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_SkillImageFilename.png)

> 3 - frame count  
> 5 - frame change speed

Examples of usage:
```js
<ABS>
...
skillImg:firebullet(3,5)
extraAnimation:MeteorRain(19,3)
</ABS>
```

***


### Animation Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `animaXAction:S` | [AnimaX](https://kdworkshop.net/plugins/animax/) plugin action for character when use skill, for more info read [this](https://github.com/KageDesu/Alpha-ABS/wiki/AnimaX---ABS-Animation-System#create-custom-actions-for-skills) | Action Name | -
| `actionStartDelay:X` | From 0 to X. Delay after skill animation `animaXAction` starts and before skill executed. Recommended not more then 60. | in frames (60 = 1 second) | 0

Example `actionStartDelay:0`  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_AnimaXDelay_Without.gif)

Example `actionStartDelay:30`  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_AnimaXDelay_With.gif)

***

### Other Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `hideOutsideABS:Z` | if 1 - skill will be hided in default battle system, only can be used on map in ABS mode | - | 0
| `onHit:A` | Script called (relaitve target) when skill hit target | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `onStart:A` | Script called (relative skill user) when skill executed | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `onDone:A` | Script called (relative skill user) when skill ends | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `ssImg:S` | Image that will be using istead icon in Skill Slot ![AABSZ_ssimg_short](https://user-images.githubusercontent.com/17162746/165171270-2e28739d-8372-461e-aec3-5f854ce27d73.png) | image name from 📁 img/Alpha/ | -

