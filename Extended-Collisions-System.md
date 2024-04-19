⚠️ Information actual for version 0.9.3 and above

***

## 1. How activate Extended Collisions System

Turn ON plugin parameter `Is Use Extended Collisions?`

![Parameters](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/aa58b055-77e8-4a79-ab1f-e0504cf51c00)

All events automatically get collider, you can change default collider for events, changing plugin parameter `Default collider for Event`

## 2. Collisions Layer

Press `C` keyboard key to Turn ON/OFF collision layer (for development and test purposes)

![collisionsLayerOnOff](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/8d23a4ab-7fa5-4897-b6d1-353befcf0c1b)

Colors:
* Yellow - player and followers colliders
* Green - terrain tags colliders
* Blue - events colliders
* Purple - regions colliders
* Red - projectiles colliders

You can change keyboard key, editing Plugin Parameter `Show/Hide collisions layer`
⚠️ I recommended set nothing (empty) in this parameter value before deploy game for players.

## 3. Setup colliders for Events

![Snag_2119a80a](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/49473e28-ce6a-4f28-950a-c827f4e6cd86)

You can add next comments:
* aCollider:b,X,Y,WIDTH,HEIGHT //_box (rectangle) collider_
* aCollider:c,X,Y,RADIUS //_circle collider_
* aCollider:none //_disable collider at all for this event_  

⚠️ Without spaces after commas!
Where: X,Y - offset

Example: `aCollider:b,0,0,48,48`  

Events can have many colliders.  
![Many colliders per Event](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/2cd6aa9f-4423-402c-b8fe-5f7c5248bc1b)

Colliders valid only on current event page and if event priority is `Same as characters` and event is not `Through`  

## 4. Setup collider for Characters

Character can have one collider, you can specify it in notetag for each Actor  

Use same commands, like for events, but enclosed in `<` `>`

![CharacterCollider](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/b62209c9-eb4a-4b80-8400-890a83e094d9)

You can also set `<aCollider:none>` if character don't need any collider at all  

_By default each character have 48 x 48 box collider  _

## 5. Setup colliders for Map

You can setup colliders for regions or terrain tags, via Plugin Parameters

### 5.1 Colliders for Terrain Tags

See Plugin Parameter `Terrain Tags auto colliders`  

### 5.2 Colliders for Regions

See Plugin Parameter `Regions auto colliders`  

## 6. Setup collider for Projectile (skill)

Add ABS skill parameter to Note section `colliderRadius:X` (8 by default)  
![Snag_21141548](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/2ef521d8-8cc5-4d71-9eb6-d808ff14736b)

Projectile collider is always circle, red color on collisions layer.  
![ProjectileCollider](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/9b0d5231-0c53-44d5-aace-ee7ea1a621e0)

