# Clarity Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/ClaritySpell.java)

## Targeting:
This spell can be casted by/on all living entities.

## Description:

Buff spell that modifies the reagent cost of spells casted while it's active.

## Uses:
Buff spell **Uses** increment whenever a spell is cast with the buff active.

## Configuration:
| Option | Description | Default Value |
|---|---|---|
| `multiplier` | A number to multiply spell costs by. If you want to reduce spell costs, this number should be less than 1. | 0.5 |
| `power-affects-multiplier` | Self-explanatory. | true |
| `spells` | A list of spells to be affected by this spell. If this is empty, it will affect all spells. | null |
| `denied-spells` | A list of spells that will not be affected by this spell. | null |
| `spell-tags` | Any spell with a tag in this list will be affected by this spell. For more information about tags, check [the general configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration) | null |
| `denied-spell-tags` | Any spell with a tag in this list will not be affected by this spell. For more information about tags, check [the general configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration) | null |

## Example:
```yaml
Clarity:
    spell-class: ".buff.ClaritySpell"
    multiplier: 0.5
    duration: 60
```
