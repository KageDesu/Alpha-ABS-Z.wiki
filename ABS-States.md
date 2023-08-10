⚠️ Information actual for version 0.9 and above

## Buffs and Debuffs

![AABSZ_BuffsSeconds](https://user-images.githubusercontent.com/17162746/155199354-b40e8e5a-895c-4abb-8480-43b32e2f496f.png)

If ABS system is Active, 1 turn == 1 second. **Only on Map Scene**.  
In Menu or default Battle buffs works as usual.  


## States

Since the standard battle system is supported, States works as usual.
Add `<ABS>` to a State's note and you will make the ABS State  
**ABS states have own rules for Removal Conditions:**

1) If `Remove At Battle End` checked - then state will gone when ABS system will OF (after called script `uAPI.pauseABS()`)

2) If `Auto-Removal Timing` == `Turn End` - then state will gone after `Duration in Turns` **seconds**

![AABSZ_StateSeconds](https://user-images.githubusercontent.com/17162746/155201010-73d95e82-55b1-44b2-9948-af8d0a819396.png)

3) If `Auto-Removal Timing` == `Action End` - then state will gone after `Duration in Turns` **actions count** (like attack or any skill or item usage)    

![AABSZ_StateActionCount](https://user-images.githubusercontent.com/17162746/155201038-03acc324-c81f-4a4e-9f96-b2c1a9a5994d.png)

**Moving Restriction (Stun)**

Since update 0.7.5 you can set restriction **Cannot Move** for restrict character movement (stun)  

![AABSZ_stunState](https://user-images.githubusercontent.com/17162746/184888698-d9ac2c78-55f8-4a5a-a116-0d34279df87e.png)


**Other options works as usual**

⚠️ ABS States also works as usual in default battle system, ABS rules applied only on Scene Map with ABS is ON  

You can define ABS parameters in Note section for ABS states like for Skills and Enemies. See parameter table below.  

---

## Overlays

Since update 0.7 you can use State **[SV] Overlay** animation    

![stateOverlay](https://user-images.githubusercontent.com/17162746/180620349-5289c554-591a-4eed-ab3d-24472848d7c6.png)

![AABSZ_StateOverlay1](https://user-images.githubusercontent.com/17162746/180620355-f2f31e06-8616-43e0-b561-4dd09ef706fb.gif)

![AABSZ_StateOverlay2](https://user-images.githubusercontent.com/17162746/180620359-6045d073-b9ac-4222-9763-e5315b5f4936.gif)

---

## Custom Overlay

Since update 0.9 you can add notetag `<svOverlay:NAME>` for use custom image (from img/pictures folder) as overlay
_Image should be 768 x 96 and have 8 frames (96 x 96)_

![stateOverlay](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/5453fa76-efca-4497-b306-37267cccba97)


---

## ABS States parameters

All parameters should be between `<ABS>` `</ABS>`

```js
// X - Number value
// Z - Only 1 or 0 value (True = 1, False = 0)
// S - Text value
// A - Script action
```
| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<onStart:A>` | action when state is recived | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `<onEnd:A>` | action when state gone | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `<onTick:A>` | action every second | [Script action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) | -
| `<activeSkill:X, X, X>` | execute skill on target during state | Skill ID, Rate (perform once in X second), max radius (for select targets), if 0 - self (state owner) ![ActiveState](https://user-images.githubusercontent.com/17162746/180620533-a39f765c-d30a-461b-b3db-60abb6e0adba.png) | -
| `<speedMod:X>` | modify moving speed (move speed * X) | Float value | -

Examples for `speedMod`:
```js
speedMod: 0.5 \\ slow down character 50%
speedMod: 1.2 \\ make character moving 20% faster
```

Example of simple DOT (damage over time) state using `<activeSkill>` ABS parameter
<img width="838" alt="2023-01-17_0-51-44" src="https://user-images.githubusercontent.com/17162746/212771141-cdfb6c9b-b781-4963-b6f9-b3919b1f8d33.png">

⚠️ More examples for `activeSkill` you can find in Demo Project, map Active State (ID 34) 🗺️

---

## States and Buffs UI configuration

Character active buffs and debuffs icons you can see in top left cornver (by default)  

![AABSZ_BuffsIcons](https://user-images.githubusercontent.com/17162746/155201495-7e8d453b-7f2a-41f9-b99e-ca8c457d5b77.png)

Enemies states you can see on Enemy UI

![ABSZ_StatesOnEnemyInfo](https://user-images.githubusercontent.com/17162746/184889752-a2304964-1b4f-4e3d-a624-4fddf756718b.png)

You can configurate states and buffs count and styling via Plugin Parameters -> **Buffs And States Settings** group  

![2022-08-16_16-17-59](https://user-images.githubusercontent.com/17162746/184889404-ae6e69db-69ae-4968-96c0-69dc4bd11db2.png)

Since update 0.7.5 states can be also above characters [optional]  
![AABSZ_StatesAbove1](https://user-images.githubusercontent.com/17162746/184889644-fe0cf4f7-a3b3-4b7c-8c5c-529a9366466c.gif)  
![AABSZ_StatesAbove2](https://user-images.githubusercontent.com/17162746/184889658-ae3c464c-a2bd-4a12-90a6-489c3617ac92.gif)

  
![AABSZ_StateIconsPP](https://user-images.githubusercontent.com/17162746/184889689-22f59288-81f5-46d3-a856-9ddb98f23169.png)


---