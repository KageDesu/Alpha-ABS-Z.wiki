⚠️ Information actual for version 0.1 and above

# How configurate Enemy  

## Database

> Not one of the ABS parameter is not required, you can create enemy with empty Note. 
> In this case all parameters will be setted automatically with default values.

Puts ABS parameters in enemy **Note** section in `<ABS>` and `</ABS>` block  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AEP_Database.png)

_Example:_
```js
<ABS>
hitAnimationId:136
faceName:monster
faceIndex:2
</ABS>
```

## Event

You can write ABS parameters directly in event for create unique enemy instances. Parameters in event will override database parameters and take effect only on this enemy event on map.

Puts ABS parameters separated, each in `<>` as comments in Enemy Event page (below `<ABS:X>`)  

![](https://github.com/KageDesu/TestRepo/blob/master/ABSWIKI/AEP_Event.png)

_Example:_
```js
<ABS:10>
<shatterEffect:0>
<hitAnimationId:136>
```

***


# ABS Parameters Table  

