# Riptide Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/RiptideSpell.java)

### **DISCLAIMER:** This spell does not exist in MagicSpells Version 4.0-Beta-10 and requires Version 4.0-Beta-11 or higher to be used.

**Description:** Targeted spell. Causes the entity to play the Riptide animation for a specified duration of time.

### Configuration:
| **Option** | **Description** | **Default Value** |
| -------- | ----------- | ------------- |
| `duration` | Duration specified in ticks before the Riptide animation ends. Set to 0 to define an infinite duration. | 40 (Integer) |

### Example:
```yaml
RiptideSpell:
    spell-class: ".targeted.RiptideSpell"
    duration: 40
```