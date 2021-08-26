⚠️ Information actual for version 0.1 and above

If you don't know how create ABS skill - read [this](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Skills) first  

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
