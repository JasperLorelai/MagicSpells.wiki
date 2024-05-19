[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/SwitchSpell.java)

```yml
spell-class: ".targeted.SwitchSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that switches you with your target.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `switch-back` | Defines should caster swap back with target after some time. Defines in ticks. | Integer | `0` |



# Example:

```yaml
switchspell:
  spell-class: ".targeted.SwitchSpell"
  switch-back: 0
```
