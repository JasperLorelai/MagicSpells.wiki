[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/AgeSpell.java)

```yml
spell-class: ".targeted.AgeSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

A spell that sets the age of animals.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `age` | The age negative values will give you a baby. | Integer | `0` |
| `set-maturity` | If set to false won't change the state of the animal. | Boolean | `true` |
| `apply-age-lock` | If set to true locks the animal at the set age. | Boolean | `false` |



# Example:

```yml
age:
    spell-class: ".targeted.AgeSpell"
    age: 0
    set-maturity: true
    apply-age-lock: false
```
