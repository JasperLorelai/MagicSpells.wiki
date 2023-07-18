# Modify Cooldown Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ModifyCooldownSpell.java)

Targeted spell that changes the cooldown of specified spells. 

# Configuration:

| Option | Description | Default Value |
|---|---|---|
| `seconds` | Amount of seconds to remove from cooldowns. Applies before the multiplier is used. | 1 |
| `multiplier` | A number to multiply the cooldown by. Accepts decimal inputs. Applied after the seconds have been removed from the cooldown. | 0 |
|  | This spell depends on the [Spell Filter](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter) options. |  |

# Example:
```yaml
ModifyCooldown:
    spell-class: ".targeted.ModifyCooldownSpell"
    seconds: 5
    multiplier: 0.3
    spells:
        - Silence
        - Disarm
        - Cleanse
```
