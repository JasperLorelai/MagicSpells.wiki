[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/FlySpell.java)

```yml
spell-class: ".targeted.FlySpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that sets the player's flying state.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `target-state` |  | [Boolean State](Other-Data-Types#boolean-state) | `"toggle"` |
| `set-flying` | **Since 4.0 Beta 13.** Sets the target in flight state. When false, it will just allow the target to fly on demand. | Boolean | `false` |



# Example:

```yml
fly:
    spell-class: ".targeted.FlySpell"
    target-state: toggle
    target-self: true
```
