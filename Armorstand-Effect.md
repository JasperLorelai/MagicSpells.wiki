[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/ArmorStandEffect.java)

```yml
effect: armorstand
```



# Description:

This effect only works on the `projectile` effect position. The effect spawns an armor stand and teleports along the projectile's path.



# Configuration:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `armorstand` | A configuration section holding [[Entity Data]]. | Section |  |
| `gravity` |  | Boolean | `false` |
| `custom-name` |  | [Rich Text](Expression#rich-text) |  |
| `custom-name-visible` |  | Boolean | `false` |
| `head` |  | [Magic Item in string form](Cast-Items) |  |
| `mainhand` |  | [Magic Item in string form](Cast-Items) |  |
| `offhand` |  | [Magic Item in string form](Cast-Items) |  |



# Example:

```yml
effects:
    eff1:
        position: projectile
        effect: armorstand
        armorstand:
            head: pumpkin
            gravity: false
```
