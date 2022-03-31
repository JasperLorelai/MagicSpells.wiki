[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/LightwalkSpell.java)

## Targeting:
This spell can only be casted by/on players.

## Description:
Buff spell that lights up the player's path.

## Uses:
Buff spell **Uses** increment whenever the player moves.

## Configuration:
| Option | Description | Default Value |
|---|---|---|
| `material` | material of the light block | glowstone |
| `allowed-types` | material list to allow the light block to spawn | null |

## Example:
```yaml
lightwalk:
    spell-class: ".buff.LightwalkSpell"
    name: lightwalk
    cast-item: golden_boots
    description: Light your path.
    material: glowstone
    allowed-types:
        - grass_block
    cost:
        - mana 25
        - torch 3
    use-cost:
        - torch 1
    use-cost-interval: 25
    str-cost: 25 mana and 3 torches, plus 1 torch occasionally
    str-cast-self: Light appears at your feet.
    str-fade: The light at your feet goes out.
```