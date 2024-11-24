[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/CarpetSpell.java)

```yml
spell-class: ".buff.CarpetSpell"
```



# Targeting:

This spell can be cast by/on all living entities.



# Description:

Summon a carpet at the entity's feet. It will follow the entity as it moves. If it jumps, it will move up. If the entity is a player, they can sneak to make it move downwards.



# Buff Uses:

Buff spell [Uses](Buff-Spell#uses) increment whenever the carpet moves.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `platform-block` | What [material](https://jasperlorelai.eu/paperdocs/org/bukkit/Material.html#enum-constant-summary) the platform is made of. | String | `"glass"` |
| `size` |  | Integer | `2` |



# Example:

```yml
carpet:
    spell-class: ".buff.CarpetSpell"
    size: 2
    platform-block: glass
    duration: 10
```
