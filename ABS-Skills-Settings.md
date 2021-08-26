⚠️ Information actual for version 0.1 and above

# About new ABS skills

All skills in Alpha ABS Z not require target and works in different way then in [Alpha ABS](https://kdworkshop.net/plugins/alpha-abs/)  
Skills not have specified types (1, 2, 3), but have 4 fundamental settings:  
* **radius**  - skill effect zone radius in map cells. _Minimum value is 1._

* **range**  - max distance (in map cells) for skill. _From 0 to X_  
> 0 - effect on self  
> 1 - effect on facing target (for melee)  

* **direction**  - can be three values: 0, 1, 2 
> 0 - facing direction  
> 1 - point position (mouse click position)  
> 2 - point direction (mouse click direction)  

* **speed** - effect apply speed (fly to target speed)  
> 0 - skill will be applied instantly  
> More 0 - for skill will be created projectile on map (vector)  

## Attack Skill 

⚠️ If you not config Attack skill (001), will be applied default settings  

```js
<ABS>
radius:1
range:1
direction:0
noContact:0
speed:0
reloadTime:2
actionStartDelay:10
animaXAction:Attack
</ABS>
```

In RPG Maker all weapon by default using Attack (001) skill, but you can change Attack skill with
equipped another weapon by Traits: Attack -> Attack Skill  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_HowChangeAttackSkill.png)

## Some Skills Examples

You can find different skills examples in Demo Project Database, from ID 300  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_DB_Examples.png)

**Melee attack**

Skill 309 in Demo Project  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_Ex_Melee.gif)

**Character direction projectile**

Skill 301 in Demo Project

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_Ex_DirProj.gif)

**AOE around character**

Skill 303 in Demo Project

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_Ex_InstAroundUser.gif)

**AOE with area selection**

Skill 302 in Demo Project

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_Ex_InstSelectZone.gif)

**Projectile exact in point (cursor)**

Skill 305 in Demo Project

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_Ex_ProjInPoint.gif)

**Projectile in point (cursor) direction**

Skill 306 in Demo Project

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_Ex_ProjToPointDir.gif)

***

# How setup ABS Skill

In Alpha ABS Z all ABS skill parameters should be in Note section in block from `<ABS>` to `</ABS>`  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_ABS_SettingsGroup.png)

ABS skills on map **NOT USE** next default settings from Database:
> Scope  
> Occasion  
> Speed  
> Repeat  

_But this settings uses in default battle system if you want use ABS skill in default battle as well_

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_DB_Settings.png)

***

# ABS Parameters Table  

```js
// X - Number value
// Z - Only 1 or 0 value (True = 1, False = 0)
// S - Text value
// A - Script action
```

### Base Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `radius:X` | skill effect zone radius in map cells. _Minimum value is 1._ | map cells count | 1
| `range:X` | max distance for skill, 0 - effect on self, 1 - effect on facing target (for melee) | map cells count | 1
| `direction:X` | 0 - facing direction, 1 - point position (mouse click position), 2 - point direction (mouse click direction) | can be three values: 0, 1, 2 | 0
| `speed:X` | effect apply speed (fly to target speed), 0 - skill will be applied instantly, more 0 - for skill will be created projectile on map (vector) | fly speed value, more - faster | 0

### Main Group

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `friendlyEffect:Z` | if 1 - skill effect can be applied on allies (for create healing, buff or friendlyfire skills) | - | 0
| `opponentsEffect:Z` | if 1 - skill effect can be applied on enemies | - | 1
| `reloadTime:X or S` | skill reload (cooldown) time after using. ![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/Skill_reloadTime.png) See examples below | Can be value in seconds or formula | 0

Examples of `reloadTime`:
```js
reloadTime: 4 \\ 4 seconds reload after skill using
reloadTime: this.agi - this.hp / 10 \\ reload time calculated by formula (result in seconds)
```
