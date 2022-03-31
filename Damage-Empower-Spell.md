# Damage Empower Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/DamageEmpowerSpell.java)

## Targeting:
This spell can be casted by/on all living entities.

## Description:
Buff spell that modifies the damage of spells.

## Uses:
Buff spell **Uses** increment whenever a damage spell is cast with the buff active.

## Configuration:
| Option | Description | Default Value |
|---|---|---|
| `damage-multiplier` | A number to multiply spell damage by. If you want to reduce spell damage, this number should be less than 1. | 1.5 |
| `spells` | A list of spells to be affected by this spell. If this is empty, it will affect all spells. | null |
| `denied-spells` | A list of spells that will not be affected by this spell. | null |
| `spell-tags` | Any spell with a tag in this list will be affected by this spell. For more information about tags, check [the general configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration) | null |
| `denied-spell-tags` | Any spell with a tag in this list will not be affected by this spell. For more information about tags, check [the general configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration) | null |

## Example:
```yaml
Damage-Empower:
    spell-class: ".buff.DamageEmpowerSpell"
    damage-multiplier: 1.5
    duration: 60
```
