[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/LightwalkSpell.java)

```yml
spell-class: ".buff.LightwalkSpell"
```



# Targeting:

This spell can only be cast by/on players.



# Description:

A buff spell that lights up the player's path.



# Buff Uses:

Buff spell [Uses](Buff-Spell#uses) increment whenever the player moves.



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `block-type` | [Block](Other-Data-Types#block-data) used as the light source. | String | `light` | `true` |
| `allowed-types` | [Material](https://jasperlorelai.eu/paperdocs/org/bukkit/Material.html#enum-constant-summary) list to allow the light block to spawn. | String List | `[air]` | `false` |
| `y-offset` | Offset of the light block along the y-axis. | Double | `0` | `true` |



# Example:

```yml
glowstone-walk:
    spell-class: ".buff.LightwalkSpell"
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
