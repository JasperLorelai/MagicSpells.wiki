[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/TagEntitySpell.java)

```yml
spell-class: ".targeted.TagEntitySpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Manages scoreboard tags of the targeted entity.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `tag` | Defines the tag name. Supports variable replacement (of caster's variables). | String |  |
| `operation` | Valid operations: `add` (or `insert`), `remove` (or `take`), and `clear`. | String | `"add"` |
