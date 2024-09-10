[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/MountSpell.java)

```yml
spell-class: ".targeted.MountSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that makes you ride your target or reverse.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `duration` | Duration of the spell (in ticks). | Integer | `0` |
| `reverse` | Defines if the target should ride you instead. | Boolean | `false` |



# Example:

```yml
Mount:
    spell-class: ".targeted.MountSpell"
    duration: 200
```
