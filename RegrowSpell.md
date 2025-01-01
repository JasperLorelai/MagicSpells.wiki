[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/RegrowSpell.java)

```yml
spell-class: ".targeted.RegrowSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that regrows a Sheep's wool. **Since 4.0 Beta 17** this spell can target Sheep and Bogged.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `force-wool-color` | If this is `false`, a Sheep will regrow its natural wool color. | Boolean | `false` |
| `wool-color` | If `force-wool-color` is `true`, this defines the color of the wool. | [DyeColor](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |  |
| `random-wool-color` | If `force-wool-color` and this is `true`, the Sheep's color will be randomised. | Boolean | `false` |



# Example:

```yml
RegrowSpell:
    spell-class: ".targeted.RegrowSpell"
    force-wool-color: true
    wool-color: white
```
