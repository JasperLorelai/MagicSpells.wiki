# Spell Haste Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/SpellHasteSpell.java)

## Targeting:
This spell can be casted by/on all living entities.

## Description:
Buff spell that changes cooldown and cast times.

## Uses:
* Buff spell doesn't have **Uses**.

## Configuration:
| Options | Description | Default Value |
| --- | --- | --- |
| `cast-time-mod-amt` | The amount to change the cast time by, as a percentage. A negative number reduces the cast time, while a positive number will increase it. | -25 |
| `cooldown-mod-amt` | The amount to change the cooldown by, as a percentage. A negative number reduces the cooldown, while a positive number will increase it. | -25 |
|| This spell supports [Spell Filter](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter) options. ||

## Example:
```yaml
SpellHaste:
      spell-class: ".buff.SpellHasteSpell"
      cooldown: 60
      duration: 15
      cast-time-mod-amt: -50
      cooldown-mod-amt: -50
      cost:
        - 331 3
      str-cost: 3 redstone dust
      str-cast-self: Your mind quickens, allowing you to cast faster!
      str-fade: Your mind slows again.
```
