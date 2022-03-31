# Reach Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/ReachSpell.java)

## Targeting:
This spell can only be casted by/on players.

## Description:
Buff spell that lets the player place and (instantly) destroy blocks.

## Uses:
Buff spell **Uses** increment whenever the player right clicks or left clicks.

## Configuration:
| Option | Description | Default Value |
|---|---|---|
| `range` | The range, in blocks, which the caster can now place and break. | 15 |
| `consume-blocks` | Whether to use blocks in the player's inventory as a cost for placement. | true |
| `drop-blocks` | Whether broken blocks should drop as items. | true |
| `disallowed-break-blocks` | A list of blocks that are not allowed to be broken by this spell. | null |
| `disallowed-place-blocks` | A list of blocks that are not allowed to be placed by this spell. | null |

## Example:
```yaml
reach:
    spell-class: ".buff.ReachSpell"
    name: reach
    spell-icon: dispenser
    description: Place and destroy blocks from far away.
    cast-item: stick
    cooldown: 120
    duration: 60
    range: 15
    consume-blocks: true
    drop-blocks: true
    disallowed-break-blocks:
        - air
        - bedrock
    disallowed-place-blocks:
        - air
        - bedrock
    cost:
        - mana 50
    str-cost: 50 mana
    str-cast-self: You gain the ability to manipulate the world around you.
    str-fade: You can no longer manipulate the world around you.
```