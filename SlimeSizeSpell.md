[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/SlimeSizeSpell.java)

```yml
spell-class: ".targeted.SlimeSizeSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Sets slime's size.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `size` | Modifies the Slime's size through [Assignment](Variable-Modification#assignment) as if it was a numeric variable. | String | `=5` |
| `min-size` | Minimum size. | Integer | `0` |
| `max-size` | Maximum size. | Integer | `20` |



# Example:

```yml
slime: 
    spell-class: ".targeted.SlimeSizeSpell"
    cast-item: stick
    cooldown: 15
    size: "=2"
```
