[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/ClaritySpell.java)

```yml
spell-class: ".buff.ClaritySpell"
```


# Targeting:

This spell can be cast by/on all living entities.



# Description:

A buff spell that modifies the reagent cost of spells cast while it's active.



# Buff Uses:

Buff spell [Uses](Buff-Spell#uses) increment whenever a spell is cast with the buff active.



# Configuration:

* This spell supports [Spell Filter](Spell-Filter#config) options.
* **Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `multiplier` | A number to multiply spell costs by. If you want to reduce spell costs, this number should be less than 1. | Float | `0.5` |
| `power-affects-multiplier` |  | Boolean | `true` |
| `constant-multiplier` | **Since 4.0 Beta 13** Defines expression evaluation behaviour. | Boolean | `true` |



# Example:

```yml
Clarity:
    spell-class: ".buff.ClaritySpell"
    multiplier: 0.5
    duration: 60
```
