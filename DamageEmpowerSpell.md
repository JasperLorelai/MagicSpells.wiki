[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/DamageEmpowerSpell.java)

```yml
spell-class: ".buff.DamageEmpowerSpell"
```



# Targeting:

This spell can be cast by/on all living entities.



# Description:

A buff spell that modifies the damage of spells.



# Buff Uses:

Buff spell [Uses](Buff-Spell#uses) increment whenever a damage spell is cast with the buff active.



# Configuration:

* This spell supports [Spell Filter](Spell-Filter#config) options.
* **Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `damage-multiplier` | A number to multiply spell damage by. If you want to reduce spell damage, this number should be less than 1. | Float | `1.5` |
| `constant-damage-multiplier` | **Since 4.0 Beta 13.** Defines expression evaluation behaviour. | Boolean | `true` |
| `flat-modifier` | **Since 4.0 Beta 14.** Applies a flat modifier to damage. | Double | `0` |
| `constant-flat-modifier` | **Since 4.0 Beta 14.** Defines expression evaluation behaviour. | Boolean | `true` |



# Example:

```yml
Damage-Empower:
    spell-class: ".buff.DamageEmpowerSpell"
    damage-multiplier: 1.5
    duration: 60
```
