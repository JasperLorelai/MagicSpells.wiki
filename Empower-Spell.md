# Empower Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/EmpowerSpell.java)

## Targeting:
This spell can be casted by/on all living entities.

## Description:
Buff spell that increases spell power of spells casted while it's active by a multiplier.

## Uses:
Buff spell **Uses** increment whenever a spell's power is modified.

## Configuration:
| Option | Description | Default Value |
|---|---|---|
| `power-multiplier` | The amount to multiply spell power by. 1 means the spell power stays the same. | 1.5 |
| `max-power-multiplier` | The maximum you can multiply your spell power to. Useful to prevent stacking. | 1.5 |
| `power-affects-multiplier` | Self-explanatory. | true |
| `spells` | A list of spells to multiply in power. If left blank, this will empower all spells. | null |
| `denied-spells` | A list of spells to exclude from the power multiplication. | null |
| `spell-tags` | Any spell with a tag in this list will be affected by this spell. For more information about tags, check [the general configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration) | null |
| `denied-spell-tags` | Any spell with a tag in this list will not be affected by this spell. For more information about tags, check [the general configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration) | null |

## Example:
```yaml
Empower:
    spell-class: ".buff.EmpowerSpell"
    power-multiplier: 2.0
    max-power-multiplier: 4.0
    duration: 10
    str-cast-self: "You feel empowered."
    str-cast-others: "%a powers up!"
```