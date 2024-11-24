[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/EmpowerSpell.java)

```yml
spell-class: ".buff.EmpowerSpell"
```



# Targeting:

This spell can be cast by/on all living entities.



# Description:

A buff spell that increases the spell power of spells cast while it's active by a multiplier.



# Buff Uses:

Buff spell [Uses](Buff-Spell#uses) increment whenever a spell's power is modified.



# Configuration:

* This spell supports [Spell Filter](Spell-Filter#config) options.
* **Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `power-multiplier` | The amount to multiply spell power by. 1 means the spell power stays the same. | Float | `1.5` |
| `max-power-multiplier` | The maximum you can multiply your spell power to. Useful to prevent stacking. | Float | `1.5` |
| `constant-multiplier` | **Since 4.0 Beta 13** Defines expression evaluation behaviour. | Boolean | `true` |
| `power-affects-multiplier` |  | Boolean | `true` |



# Example:

```yml
Empower:
    spell-class: ".buff.EmpowerSpell"
    power-multiplier: 2.0
    max-power-multiplier: 4.0
    duration: 10
    str-cast-self: "You feel empowered."
    str-cast-others: "%a powers up!"
```
