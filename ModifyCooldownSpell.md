[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ModifyCooldownSpell.java)

```yml
spell-class: ".targeted.ModifyCooldownSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description

A targeted spell that changes the cooldown of specified spells. 



# Configuration:

* This spell supports [Spell Filter](Spell-Filter#config) options.
* **Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `seconds` | Amount of seconds to remove from cooldowns. This applies before the multiplier is used. | Float | `1` |
| `power-affects-seconds` | **Since 4.0 Beta 13.** | Boolean | `true` |
| `multiplier` | A number to multiply the cooldown by. Accepts decimal inputs. Applied after the seconds have been removed from the cooldown. | Float | `0` |
| `power-affects-multiplier` | **Since 4.0 Beta 13.** | Boolean | `true` |



# Example:

```yml
ModifyCooldown:
    spell-class: ".targeted.ModifyCooldownSpell"
    seconds: 5
    multiplier: 0.3
    spells:
        - Silence
        - Disarm
        - Cleanse
```
