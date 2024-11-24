[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/ImpactRecordSpell.java)

```yml
spell-class: ".buff.ImpactRecordSpell"
```

# Targeting:
This spell can be cast by/on all living entities.

# Description:
While active, the spell saves the internal spell name of spells that the entity gets targeted by in a string variable.

# Buff Uses:
Buff spell [Uses](Buff-Spell#uses) increment whenever the entity is targeted.

# Configuration:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `variable-name` |  | String |  |
| `record-cancelled` | Defines whether the spell should record cancelled spells too. | Boolean | `false` |
| `filter` |  | [Spell Filter config section](Spell-Filter#config) |  |

# Example:
```yml
variables:
    recordedSpell:
        type: playerstring

record:
    spell-class: ".buff.ImpactRecordSpell"
    duration: 100
    variable-name: recordedSpell
    filter:
        denied-spell-tags:
            - NotRecordable
```
