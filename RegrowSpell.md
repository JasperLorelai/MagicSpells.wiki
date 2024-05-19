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

A targeted spell that regrows sheep's wool.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `wool-color` | Color of the wool. | [DyeColor](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |  |
| `force-wool-color` | Should it force the wool's color? | Boolean | `false` |
| `random-wool-color` | Should it make the wool color random? | Boolean | `false` |



# Example:

```yml
RegrowSpell:
    spell-class: ".targeted.RegrowSpell"
    force-wool-color: true
    wool-color: white
```
