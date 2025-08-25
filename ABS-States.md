⚠️ Information actual for version 0.10.3 and above

# ABS States and Buffs Guide

This guide covers how States and Buffs work in the Alpha ABS Z system, including their unique timing mechanics, configuration options, and visual customization.

## Table of Contents
- [Buffs and Debuffs](#buffs-and-debuffs)
- [ABS States](#abs-states)
- [State Removal Conditions](#state-removal-conditions)
- [Movement Restrictions](#movement-restrictions)
- [Visual Overlays](#visual-overlays)
- [ABS State Parameters](#abs-state-parameters)
- [UI Configuration](#ui-configuration)

## Buffs and Debuffs

![AABSZ_BuffsSeconds](https://user-images.githubusercontent.com/17162746/155199354-b40e8e5a-895c-4abb-8480-43b32e2f496f.png)

### Timing System
When the ABS system is **Active**: `1 turn = 1 second` (Map Scene only)  
In **Menu** or **Default Battle**: Buffs work as usual with turn-based timing

### How Buffs Work in ABS
- **Parameter modifications** (ATK, DEF, etc.) apply immediately
- **Duration countdown** happens in real-time seconds instead of turns
- **Visual indicators** show remaining time
- **Stacking rules** follow standard RPG Maker mechanics  


## ABS States

### Creating ABS States
To create an ABS State, add `<ABS>` to a State's **Note** field in the database.

```
<ABS>
</ABS>
```

### Compatibility
- **Standard Battle**: ABS States work normally in default battle system
- **ABS Rules**: Special timing and behavior only apply on Map Scene with ABS enabled
- **Backward Compatible**: Non-ABS states continue working as usual

## State Removal Conditions

ABS States have **unique removal rules** that differ from standard RPG Maker timing:

### 1. Battle End Removal
**When**: `Remove At Battle End` is checked  
**Trigger**: State is removed when ABS system is turned OFF  
**Script**: After calling `uAPI.pauseABS()`

### 2. Time-Based Removal
**When**: `Auto-Removal Timing` = `Turn End`  
**Trigger**: State is removed after `Duration in Turns` **seconds**  

![AABSZ_StateSeconds](https://user-images.githubusercontent.com/17162746/155201010-73d95e82-55b1-44b2-9948-af8d0a819396.png)

**Example**: Duration = 10 means the state lasts for 10 seconds in ABS mode

### 3. Action-Based Removal  
**When**: `Auto-Removal Timing` = `Action End`  
**Trigger**: State is removed after `Duration in Turns` **actions performed**  
**Actions Include**: Attacks, skills, item usage

![AABSZ_StateActionCount](https://user-images.githubusercontent.com/17162746/155201038-03acc324-c81f-4a4e-9f96-b2c1a9a5994d.png)

**Example**: Duration = 3 means the state lasts for 3 actions (attacks/skills/items)

### Removal Priority
1. **Action Count** (if Action End timing)
2. **Time Limit** (if Turn End timing) 
3. **Battle End** (if ABS system disabled)
4. **Manual Removal** (via script or other effects)

## Movement Restrictions

### Stun/Immobilization
Since version 0.7.5, you can create stun effects using the **Cannot Move** restriction.

![AABSZ_stunState](https://user-images.githubusercontent.com/17162746/184888698-d9ac2c78-55f8-4a5a-a116-0d34279df87e.png)

### How Stun Works
- **Movement Blocked**: Character cannot move using directional input
- **Actions Allowed**: Character can still perform skills and attacks
- **Visual Feedback**: Character sprite may show restricted animation
- **Duration**: Follows normal state removal rules (time or action-based)

### Use Cases
- **Crowd Control**: Prevent enemy movement while allowing counterplay
- **Puzzle Mechanics**: Create movement-based challenges
- **Combat Strategy**: Tactical positioning effects

**Other restriction options work as usual** (Cannot Use Magic, Cannot Use Skills, etc.)  

---

## Visual Overlays

### Standard SV Overlays
Since version 0.7, you can use State **[SV] Overlay** animations for visual effects.

![stateOverlay](https://user-images.githubusercontent.com/17162746/180620349-5289c554-591a-4eed-ab3d-24472848d7c6.png)

#### Examples of SV Overlay Effects

**Poison Effect**  
![AABSZ_StateOverlay1](https://user-images.githubusercontent.com/17162746/180620355-f2f31e06-8616-43e0-b561-4dd09ef706fb.gif)

**Fire/Burn Effect**  
![AABSZ_StateOverlay2](https://user-images.githubusercontent.com/17162746/180620359-6045d073-b9ac-4222-9763-e5315b5f4936.gif)

### Custom Image Overlays
Since version 0.9, you can use custom overlay images with the `<svOverlay:NAME>` notetag.

![stateOverlay](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/5453fa76-efca-4497-b306-37267cccba97)

#### Custom Overlay Requirements
- **Location**: Place in `img/pictures/` folder
- **Size**: 768 x 96 pixels total
- **Format**: 8 frames of 96 x 96 pixels each
- **Animation**: Frames play in sequence automatically

#### Usage Example
```
<ABS>
<svOverlay:MyCustomEffect>
</ABS>
```

This will use `img/pictures/MyCustomEffect.png` as the overlay animation.

### Overlay Best Practices
✅ **Use appropriate colors** that contrast with game environments  
✅ **Keep animations subtle** to avoid visual clutter  
✅ **Test visibility** on different map backgrounds  
✅ **Consider performance** when using many animated overlays


---

## ABS State Parameters

You can define custom ABS parameters in the **Note** section for enhanced state behavior. All parameters must be placed between `<ABS>` and `</ABS>` tags.

### Parameter Types
```javascript
// X - Number value
// Z - Boolean value (1 = True, 0 = False)  
// S - Text/String value
// A - Script Action (see SActions guide)
```

### Complete Parameter Reference

| Parameter | Type | Description | Example | Default |
|-----------|------|-------------|---------|---------|
| `<onStart:A>` | Script Action | Executes when state is applied | `<onStart:se_Bell1,an_50>` | - |
| `<onEnd:A>` | Script Action | Executes when state is removed | `<onEnd:ef_shake_5>` | - |
| `<onTick:A>` | Script Action | Executes every second while active | `<onTick:an_75>` | - |
| `<activeSkill:X,X,X>` | Numbers | Auto-cast skill during state | `<activeSkill:25,2,3>` | - |
| `<speedMod:X>` | Float | Modifies movement speed | `<speedMod:0.5>` | - |
| `<svOverlay:S>` | String | Custom overlay image name | `<svOverlay:PoisonEffect>` | - |

### Parameter Details

#### Script Actions (`onStart`, `onEnd`, `onTick`)
Use [ABS Script Actions (SActions)](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Script-Actions-(SAction)) for advanced behavior:

```javascript
<ABS>
<onStart:se_StateApply,ba_1>     // Play sound + show balloon when applied
<onTick:an_68>                   // Show damage animation every second  
<onEnd:ef_shatter_4_4,sw_10_true> // Shatter effect + activate switch when removed
</ABS>
```

#### Active Skill (`activeSkill:SKILL_ID,RATE,RADIUS`)
Automatically executes a skill on targets while the state is active:

![ActiveState](https://user-images.githubusercontent.com/17162746/180620533-a39f765c-d30a-461b-b3db-60abb6e0adba.png)

**Parameters**:
- **SKILL_ID**: Database skill ID to execute
- **RATE**: Execute once every X seconds (default: 1)
- **RADIUS**: Target selection radius in tiles (0 = self only)

**Examples**:
```javascript
<activeSkill:45,1,0>    // Cast skill 45 on self every 1 second
<activeSkill:78,3,2>    // Cast skill 78 on targets within 2 tiles every 3 seconds  
<activeSkill:12,0.5,1>  // Cast skill 12 on nearby targets twice per second
```

#### Speed Modification (`speedMod`)
Multiplies character movement speed by the specified value:

```javascript
<speedMod:0.5>   // Slow down by 50% (half speed)
<speedMod:1.2>   // Speed up by 20% (1.2x speed)  
<speedMod:0.1>   // Nearly immobilized (very slow)
<speedMod:2.0>   // Double speed
```

### Example State Configurations

#### Poison State (DOT - Damage Over Time)
```javascript
<ABS>
<onStart:se_Poison>
<activeSkill:89,2,0>    // Cast poison damage skill every 2 seconds on self
<svOverlay:PoisonBubbles>
<speedMod:0.8>          // Slightly slower movement
</ABS>
```

#### Haste/Speed Boost State  
```javascript
<ABS>
<onStart:an_speed_boost,se_SpeedUp>
<speedMod:1.5>          // 50% faster movement
<onTick:an_75>          // Show speed effect animation every second
<onEnd:se_SpeedDown>
</ABS>
```

#### Regeneration State
```javascript
<ABS>
<onStart:ba_4>          // Show heal balloon
<activeSkill:91,3,0>    // Cast heal skill every 3 seconds  
<onTick:an_heal_sparkle>
</ABS>
```

⚠️ **Find more examples** in the Demo Project, map "Active State" (ID 34) 🗺️

---

## UI Configuration

### Player States and Buffs Display
Character active buffs and debuffs are displayed in the **top-left corner** by default.

![AABSZ_BuffsIcons](https://user-images.githubusercontent.com/17162746/155201495-7e8d453b-7f2a-41f9-b99e-ca8c457d5b77.png)

### Enemy States Display
Enemy states appear on the **Enemy Info UI** when targeting or hovering over enemies.

![ABSZ_StatesOnEnemyInfo](https://user-images.githubusercontent.com/17162746/184889752-a2304964-1b4f-4e3d-a624-4fddf756718b.png)

For detailed enemy UI customization, see the [Enemy Info (UI) guide](https://github.com/KageDesu/Alpha-ABS-Z/wiki/Enemy-Info-(UI)).

### States Above Characters
Since version 0.7.5, states can optionally appear **above characters** on the map.

**Player States Above Character**  
![AABSZ_StatesAbove1](https://user-images.githubusercontent.com/17162746/184889644-fe0cf4f7-a3b3-4b7c-8c5c-529a9366466c.gif)

**Enemy States Above Character**  
![AABSZ_StatesAbove2](https://user-images.githubusercontent.com/17162746/184889658-ae3c464c-a2bd-4a12-90a6-489c3617ac92.gif)

**Plugin Parameters Configuration**  
![AABSZ_StateIconsPP](https://user-images.githubusercontent.com/17162746/184889689-22f59288-81f5-46d3-a856-9ddb98f23169.png)

### NUI Style Customization

You can customize the appearance and behavior of states/buffs by editing **NUI style files** in the `data\AABSZ\` folder.

#### Available Style Files

| File | Purpose | Description |
|------|---------|-------------|
| `NUI_CharacterBuffItem.json` | Individual buff icon styling | Size, text, effects for buff icons |
| `NUI_CharacterStateItem.json` | Individual state icon styling | Size, text, effects for state icons |
| `NUI_CharacterBuffsContainer.json` | Buff container layout | Position, spacing, max count for buffs |
| `NUI_CharacterStatesContainer.json` | State container layout | Position, spacing, max count for states |

#### NUI Editor Access
![2022-08-16_16-17-59](https://user-images.githubusercontent.com/17162746/184889404-ae6e69db-69ae-4968-96c0-69dc4bd11db2.png)

### Customization Options

#### Icon Display
- **Size**: Adjust icon dimensions (default: 32x32)
- **Spacing**: Control distance between icons
- **Maximum Count**: Limit number of visible icons
- **Text Overlays**: Show remaining time/actions

#### Positioning
- **Container Position**: Move entire buff/state area
- **Individual Spacing**: Adjust gaps between icons  
- **Above Character**: Enable floating state icons
- **Margins and Offsets**: Fine-tune positioning

#### Visual Effects
- **Outline Effects**: Add borders to icons
- **Text Formatting**: Customize fonts, colors, sizes
- **Animation**: Control fade-in/out effects
- **Background**: Add background images or colors

### Configuration Examples

#### Larger Icons with Custom Position
```json
// In NUI_CharacterBuffItem.json
"bindings": {
    "size": {
        "width": 40,   // Larger than default 32
        "height": 40
    }
}
```

#### Different State Container Position  
```json
// In NUI_CharacterStatesContainer.json
"bindings": {
    "position": {
        "x": "center",     // Center horizontally
        "y": "10hdp"       // 10 pixels from top
    }
}
```

#### Show More Icons
```json  
// In container files
"constants": {
    "maxElements": 12,    // Show up to 12 instead of 8
    "itemPosition": {
        "x": "prevEndX + 4", // Closer spacing
        "y": "center"
    }
}
```

### Troubleshooting UI Issues

❌ **Icons not showing**
- Check Plugin Parameters for states/buffs display settings
- Verify NUI files are not corrupted
- Ensure state icons are assigned in database

❌ **Text not displaying correctly**
- Check font settings in NUI files
- Verify text color contrasts with background
- Ensure font files are available

❌ **Position issues**
- Use browser developer tools to inspect elements
- Test with different screen resolutions
- Check for conflicting plugin effects

### Best Practices

✅ **Keep it readable**: Don't make icons too small or cluttered  
✅ **Test thoroughly**: Check visibility in different game scenarios  
✅ **Backup originals**: Save copies before modifying NUI files  
✅ **Use consistent styling**: Match your game's visual theme


---