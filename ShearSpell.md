[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ShearSpell.java)

```yml
spell-class: ".targeted.ShearSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Shears the targeted sheep.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `wool-color` | Color of the wool. | [DyeColor](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |  |
| `min-wool-drop` | Minimal amount of wool to drop. | Integer | `1` |
| `max-wool-drop` | Maximum amount of wool to drop. | Integer | `3` |
| `drop-offset` | Offset of the drop. | Double | `1` |
| `force-wool-color` | Should wool's color be forced? | Boolean | `false` |
| `random-wool-color` | Should the wool's color be random. | Boolean | `false` |



# Example:

```yml
shear: 
    spell-class: ".targeted.ShearSpell"
    cooldown: 15
    wool-color: white
```
