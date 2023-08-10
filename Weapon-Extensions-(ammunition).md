⚠️ Information actual for version 0.9 and above

You can create weapons that can load into itself different items as extension for Attack skill.
It's can be used as powerup for weapon or as ammunition (like arrows for Bow)

![weaponExtExample](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/912563f8-16dd-4e00-b9a3-c2b9d62c4d43)

If weapon support extensions, you will see Slot Icon near weapon icon (by default)

![weaponExtIcon](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/00d34b7e-b48e-4e76-9745-38ad2d6bcff0)


## How create weapon that supports Extensions

Add next block to weapon Note section:
```js
<AAExt>
extensions:X,X..
extensionRequire:Z
extensionConsume:Z
</AAExt>
```

Where:
`extensions` - Items ID's that can be used as extension for this weapon (can be one, or many separated by comma)  

`extensionRequire` - if 1 - you can't use weapon without at least one extension activated, 0 - you can use weapon without extensions
(if you need create weapon that require some ammunition, like bow uses arrows, then use 1)

`extensionConsume` - if 1 - with every weapon usage extension item will be consumed (by 1), 0 - not

Example for Bow (require arrows for shoot):  
![weaponExtBowDefinition](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/f555d3cf-027f-4075-b9fc-5986e2bff5e9)  
_(you can find it in Demo project)_  

Example for Sword (extensions are optional):  
![weaponExtSwordDefinition](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/1b045628-ef72-4c22-a484-8120d9238c8a)  

---

## How create extension items

1. If you want create item only as ammunition, without change any Attack skill (or weapon skill) parameters, just add `<AAExt>` to
Note section  

![weaponExtItemNOte](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/fc6525f9-18d6-4553-ba18-a4507be11aae)  

2. If you want modify Attack skill (or weapon skill) with extension, use block
```js
<AAExt>
...any ABS parameter for skills
</AAExt>
```

Extension parameters will be replace Attack skill parameters (only when extension is active)  
All available ABS parameters you can find here: [ABS Skills Settings](https://github.com/KageDesu/Alpha-ABS-Z/wiki/ABS-Skills-Settings)

![weaponExtModExampleNote](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/b6d10614-a9a4-4fc9-bc73-53d25574dd49)


---
## Visual element configuration

Edit file `data/AABSZ/WeaponSkillExtensionSlot.json` (open with any text editor).

---
## Examples

Sword that can use multiple target damage extension and fire extension

![swordExample](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/b0c602e2-bf63-4de7-b9f0-27e8c597aaed)


Different types of arrows for Bow

Explosive:  
![explosiveArrow](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/159857e7-6a9c-4547-811f-71396153ab07)

Heavy: (knockback target)  
![heavyArrow](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/59ddcce9-c2ca-4d48-b63d-7f786c403f74)

Pierce:  
![pierceArrow](https://github.com/KageDesu/Alpha-ABS-Z/assets/17162746/c1e41772-9296-4fbc-8f6a-3dae75944065)

⚠️ All this examples you can find in Demo Project  

---

