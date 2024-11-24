[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ChainSpell.java)

```yml
spell-class: ".targeted.ChainSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `true` |



# Description:

A targeted spell that will bounce from target to target.



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `spell` | [Sub-spell](Spell-chaining#sub-spells) to cast on each target. | String | `"heal"` | `false` |
| `bounces` | Number of times this spell should bounce. | Integer | `3` | `true` |
| `interval` | The interval between bounces, in server ticks. | Integer | `10` | `true` |
| `bounce-range` | How far to look for a bounce target. | Double | `8` | `true` |



# Example:

```yml
firechain:
    spell-class: ".targeted.ChainSpell"
    spell: pain
    bounces: 5
    bounce-range: 30
    interval: 10
    target-players: false
    target-non-players: true
    effects:
        eff1:
            position: line
            effect: particles
            particle-name: REDSTONE
            horiz-spread: 0.1
            vert-spread: 0.1
            color: FF0000
            count: 25
```
