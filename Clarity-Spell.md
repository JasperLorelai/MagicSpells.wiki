[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/ClaritySpell.java)

# Targeting:
This spell can be cast by/on all living entities.

# Description:
A buff spell that modifies the reagent cost of spells cast while it's active.

# [Buff Uses:](Buff-Spell#uses)
Buff spell **Uses** increment whenever a spell is cast with the buff active.

# Configuration:

| Option | Description | Default Value |
|---|---|---|
| `multiplier` | A number to multiply spell costs by. If you want to reduce spell costs, this number should be less than 1. | 0.5 |
| `power-affects-multiplier` | Self-explanatory. | true |
|| This spell supports [Spell Filter](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter) options. ||

# Example:
```yaml
Clarity:
    spell-class: ".buff.ClaritySpell"
    multiplier: 0.5
    duration: 60
```
