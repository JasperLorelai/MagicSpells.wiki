[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/DiscoverRecipeSpell.java)

```yml
spell-class: ".targeted.DiscoverRecipeSpell"
```

> [!WARNING]
> **Since 4.0 Beta 18.**



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

A spell that discovers or undiscovers recipes for a targeted player.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `discover` | When `true`, the player will discover the recipe. When `false`, they will un-discover it. | Boolean | `true` |
| `recipe` |  | [Namespace Key](https://minecraft.wiki/w/Resource_location) |  |
