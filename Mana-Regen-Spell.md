[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/ManaRegenSpell.java)

```yml
spell-class: ".buff.ManaRegenSpell"
```



# Targeting:

This spell can only be cast by/on players.



# Description:

A buff spell that increases the player's mana regen rate.



# Buff Uses:

Buff spell [Uses](Buff-Spell#uses) increment on mana regen event.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `regen-mod-amt` | The amount of additional mana to receive each mana regen "tick". | Integer | `3` |
| `constant-regen-mod-amt` | **Since 4.0 Beta 13.** Defines expression evaluation behaviour. | Boolean | `true` |



# Example:

```yml
ManaRegen:
    spell-class: ".buff.ManaRegenSpell"
    description: Increase mana regeneration for a time.
    cooldown: 300
    duration: 60
    regen-mod-amt: 3
    str-cast-self: Your thoughts race and flow with ease!
    str-fade: Your mind returns to normal.
```
