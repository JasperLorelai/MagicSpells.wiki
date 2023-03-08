# Flamewalk

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/FlamewalkSpell.java)

## Targeting:
This spell can be casted by/on all living entities.

## Description:
Buff spell that lights nearby targets on fire.

## Uses:
Buff spell **Uses** increment on `tick-interval`.

## Configuration:
| Option | Description | Default Value |
|---|---|---|
| `radius` | The area of effect to light things on fire from. | 8 |
| `fire-ticks` | How long the fire should last, in ticks. | 80 |
| `tick-interval` | How often to set new fires. | 100 |
| `check-plugins` | Self-explanatory. | true |
| `power-affects-fire-ticks` | Self-explanatory. | true |

## Example:
```yaml
Flamewalk:
    spell-class: ".buff.FlamewalkSpell"
    radius: 8
    fire-ticks: 80
    tick-interval: 100
```