⚠️ Information actual for version 0.8 and above

Since version 0.4 Alpha ABS Z can works with Alpha NET Z plugin.

⚠️ Multiplayer support in ABSZ in **[PREVIEW] mode**, can be bugs and issues. Please report if you find any to [Discord server](https://kdworkshop.net/discord-server/)

# Requirements

[Alpha NET Z](https://kdworkshop.net/plugins/alpha-net-z/) version 0.6 and above  

# Work note's

1. Support only PvE mode  
> _but you can deal damage to other players by creating_ [ABS skills](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Skills) with `<friendlyEffect:1>` ABS parameter  

2. All [Script Actions](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) synchronized automatically

3. Some enemies ABS behaviour synchronized automatically:
>`<deadSwitch:S`  
>`<eraseOnDead:Z>`    
>`<shatterEffect:Z>`     

4. Enemies spawning (every plugin methods and via uAPI) synchronized automatically since update 0.8.

⚠️ All automatic synchronization works only for players on same map  

# Game Modes

## Turn ON PvP Mode

You can Turn ON PvP mode (when player can damage antoher players)

Go to the **Plugin Parameters** -> Multiplaye group -> `Game Mode` -> select `PvP` from list

![PvPSettings](https://user-images.githubusercontent.com/17162746/191835352-93a551f8-9b26-486f-a73b-a90ceaa08e92.png)

## Extra script calls

`uAPI.getWhoKillMeInPvP(INFO_TYPE)` - return information about player that killed current client

Where  `INFO_TYPE` can ge: actor, actorId, netId, actorName, playerName, playerIndex

Example: `uAPI.getWhoKillMeInPvP("actorName");` - returns Reid (for example) if player killed this client played for Reid character



