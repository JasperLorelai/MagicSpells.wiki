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
| `block-type` | Type of block used as the light source. Supports block data. | `light` |
| `allowed-types` | Material list to allow the light block to spawn. Due to default block changes, the only option is `air`. | `null` |
| `y-offset` | Offset of the light block along the y-axis. | `0` |

## Example:
```yaml
glowstone-walk:
    spell-class: ".buff.LightwalkSpell"
    name: lightwalk
    cast-item: golden_boots
    description: Light your path.
    block-type: glowstone
    y-offset: -1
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

light-walk:
    spell-class: ".buff.LightwalkSpell"
    block-type: light[level=15]
    y-offset: 0
    allowed-types: [air]
```