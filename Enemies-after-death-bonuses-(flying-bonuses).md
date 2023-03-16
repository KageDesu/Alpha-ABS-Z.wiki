⚠️ Information actual for version 0.8.8 and above

![BonusFly1](https://user-images.githubusercontent.com/17162746/225476568-51e2c78e-89e2-4e56-bf13-d727389ae47d.gif)

**You can specify extra drops (bonuses) that will fly from enemy (after death) to player and gain some bonuses**

### How create extra drop (bonus)

1. You should add bonus in `Plugin Parameters -> Enemies Settings -> Flying bonuses`
<img width="416" alt="Snag_85331f" src="https://user-images.githubusercontent.com/17162746/225476860-e4170086-ae65-433b-b8bf-80938457ec4b.png">  

2. Bonus have many options, configurate it as you want
<img width="344" alt="Snag_852081" src="https://user-images.githubusercontent.com/17162746/225476929-e665f0b8-dabe-4fe9-acfc-fa1174ddd91b.png">  

---

### How assign to the enemy

Use ABS parameter `<bonusOnDeadIds:X,...>` for assign bonus (by Index) to enemy.

<img width="667" alt="2023-03-16_3-22-18" src="https://user-images.githubusercontent.com/17162746/225477263-83a525ac-4fa3-47fa-971c-dd35435a036a.png">

Examples:
```csharp
<bonusOnDeadIds:1,2,3> // support multiple bonuses
<bonusOnDeadIds:5> // or single only
```

When enemy is died, bonus (bonuses) will be spawned above him

---

### How call extra drop from any event

![BonusFly2](https://user-images.githubusercontent.com/17162746/225477760-3a32f1b2-39d9-4eb6-8120-40435e7d5f70.gif)

Use script call: `uAPI.spawnFlyingBonus(EVENT_ID, BONUSES);`

Examples:
```csharp
uAPI.spawnFlyingBonus(12, [1,2,3]); // spawn multiple bonuses (1,2,3) from event ID 12
uAPI.spawnFlyingBonus(43, [5]); // or single only, [] is required!
```

---

⚠️ Examples you can find in Demo Project, map ID 56 `AfterDeadBonuses`  

![FlyBonuses2](https://user-images.githubusercontent.com/17162746/225478305-1dcf6695-2a85-429f-8c5c-6f8f9bc0bec7.gif)
