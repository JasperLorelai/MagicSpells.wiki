[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/CarpetSpell.java)

## Targeting:
This spell can be casted by/on all living entities.

## Description:
Summon a carpet at the entity's feet. It will follow entity as it moves. If it jumps, it will move up. If the entity is a player, they can sneak to make it move downwards.

## Uses:
Buff spell **Uses** increment whenever the carpet moves.

## Configuration:
| Option | Description | Default Value |
$|---|---|---|
| `platform-block` | What the platform is made of. | glass |
| `size` |  | 2 |

## Example:
```yaml
carpet:
    spell-class: ".buff.CarpetSpell"
    size: 2
    platform-block: glass
    duration: 10
```
