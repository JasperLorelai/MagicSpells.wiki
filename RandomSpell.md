[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/RandomSpell.java)

> This spell extends its options from [[Instant Spell]].
```yml
spell-class: ".RandomSpell"
```



# Description:

Casts a random spell from the specified options.



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `pseudo-random` | When enabled, the same option won't be picked in sequence. | Boolean | `true` | `false` |
| `spells` | List of [sub-spells](Spell-chaining#sub-spells) to be picked. Must include probability weight (int) greater than 0 separated by a space. | String List |  | `false` |
| `check-individual-cooldowns` |  | Boolean | `true` | `true` |
| `check-individual-modifiers` |  | Boolean | `true` | `true` |



# Examples:

Realistic dice with options that can be picked in sequence.
```yml
dice:
    spell-class: ".RandomSpell"
    pseudo-random: false
    spells:
      - say1 1
      - say2 1
      - say3 1
      - say4 1
      - say5 1
      - say6 1
```

Example with pseudo randomness.
```yml
notSoRandom:
    spell-class: ".RandomSpell"
    pseudo-random: true
    spells:
      - say1 1
      - say2 1
      - say3 1
```

Despite chance being 10 on one option, this spell will switch between the two options due to pseudo-random being enabled.
```yaml
switch:
    spell-class: ".RandomSpell"
    pseudo-random: true
    spells:
      - say1 1
      - say2 10
```
