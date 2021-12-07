⚠️ Information actual for version 0.3 and above

In Alpha ABS Z Events have extra commands (via comments) for special behaviour or interactions.

## Projectile offset

`<vectorOffset:X>`

Offset Y (in px) for projectile image relative event when THIS event shoot projectile

Example:
```csharp
<vectorOffset:-24>
```

Default: from center  
![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AABSZ_VectorOffset_none.gif)  
From Example: -24 px  
![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AABSZ_VectorOffset_m24.gif)

## Projectile hit detection

You can execute [Script Action](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) when some projectile hit THIS event.

`<onVectorHit:SA>` - execute Script Action (SA) when hitted by any Projectile skill  
`<onVectorHit_ID:SA>` - execute Script Action (SA) when hitted by Projectile skill with ID

Example:
```csharp
<onVectorHit:ss_A_true> // when ANY projectile hit me, turn self.swith A ON
<onVectorHit_301:se_Blow1_80_100> // if projectile (only with skill ID 301) hit me, play SE sound 'Blow1'
```
⚠️ Support multiple defenitions

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/aabsz_onVectorHitExample2.png)

In Demo Project on Map ID 10 (Demo), you can find Event (ID 3) with example.

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/aabsz_onVectorHitExampleOnMap.png)

## Projectile block

## AI vision

## Other

[Extended Hit Boxes](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Extended-Hit-Boxes)

 