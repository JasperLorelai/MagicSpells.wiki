**Description:** This effect only works on the `projectile` effect position. The effect spawns an armor stand and teleports along the projectile's path.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/ArmorStandEffect.java)

### Configuration:
| **Option** | **Description** | **Variable Type** | **Default Value** |
| ---------- | --------------- | ----------------- | ----------------- |
| `armorstand` | A configuration section holding [Entity Data](https://github.com/TheComputerGeek2/MagicSpells/wiki/Entity-Data). | Section | null |
| `gravity` | Defines the armor stand's gravity state. | Boolean | false |
| `custom-name` | Defines the armor stand's custom name. | String | "" |
| `custom-name-visibility` | Defines the armor stand's custom name visibility. | Boolean | false |
| `head` | Defines the magic item placed on the armor stand's head. | String | "" |
| `mainhand` | Defines the magic item placed on the armor stand's main hand. | String | "" |
| `offhand` | Defines the magic item placed on the armor stand's offhand. | String | "" |

### Example:
```yaml
effects:
    eff1:
        position: projectile
        effect: armorstand
        armorstand:
            head: pumpkin
            gravity: false
```