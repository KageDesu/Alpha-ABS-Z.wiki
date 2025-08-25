⚠️ Information actual for version 0.9.3 - 0.10.2.

⚠️ Since version 0.10.3 Custom Gauges is deprecated and replaced by the new [Player Gauges](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Player-Gauges-(UI)) system and new [Enemy Info](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Enemy-Info-(UI)) system.


![custom_gauge_example](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/188e5ce5-73e3-49ea-aeec-fb91a4f4c727)

You can create custom gauges on screen. For example, it's can be used for make some boss HP gauge or for some variables.
Gauge can be global (visible on all maps), binded to ceratin map, binded to enemy (or event), show enemy HP or value of any variable.

---

### 1. You should add custom gauge visual config via Plugin Parameter `Custom Gagues`

![Custom Gauges PP](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/d4d5e276-81f3-4f20-8c7b-90003071b32a)
![Snag_3a2547b6](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/e28ccd6b-d18e-49e9-b54b-631b562e5fcf)



### 2. Add gauge to game via Script calls

#### Create gauge for variable value

```csharp
uAPI.addCustomGaugeForVariable(GAUGE_ID, VARIABLE_ID, BINDED_EVENT_ID, X, Y, IS_GLOBAL);
```

Where:  
`GAUGE_ID` - ID from gauge visual config in Plugin Parameter `Custom Gauges`   
`VARIABLE_ID` - variable Id for Gauge value, should be from 0 to 100 (%)  
`BINDED_EVENT_ID` - 0 - player, X - event ID, -1 (or null) - screen  
`X,Y` - offset in pixels, or certain position on screen if (`BINDED_EVENT_ID` is -1)  
`IS_GLOBAL` - if true - then this gauge will be visible on all maps, be sure is `BINDED_EVENT_ID` not set to certain event exists only on current map  

Example:  
uAPI.addCustomGaugeForVariable("myTestGauge", 1, 0, 100, 200, true); // global gauge on screen in position 100, 200 that show value of variable 1

#### Create gauge for ABS enemy  

```csharp
uAPI.addCustomGaugeForEnemy(GAUGE_ID, ENEMY_EVENT_ID, BINDED_EVENT_ID, X, Y);
```
Where:  
All same as above, but  
`ENEMY_EVENT_ID` - enemy event ID, gague will show this enemy HP Rate.  
  
⚠️ When enemy is died (HP <= 0), gauge will dissaper automatically!

![Snag_3a25a18e](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/b22e3b42-d502-4fbf-b455-995a84eff4a3)


---

### 3. Removing added Gauges

- Remove Gauge (added for variable)  
```csharp
uAPI.removeVariableCustomGauge(VARIABLE_ID);`
```

- Remove Gauge (added for enemy)  
```csharp
uAPI.removeEnemyCustomGauge(ENEMY_EVENT_ID);
```

---

### 4. Caption

After update 0.9.3 custom gauges supports caption text, see `Caption` plugin parameter in Gauge settings

![Custom Gauge Caption Text](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/f56e046a-d0db-4be9-b80d-110d71fb24ff)

In `Format` field:  
- Value `$1` will be replaced by current value
- Value `$2` will be replaced by max value
- Value `$3` will be replaced by rate in %

Example: `Health: $3 %`
