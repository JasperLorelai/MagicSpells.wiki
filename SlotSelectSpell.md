[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/SlotSelectSpell.java)

```yml
spell-class: ".targeted.SlotSelectSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

This is a targeted spell that forces the target to select the slot configured by the options below.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Options | Description | Type | Default |
|:--------|:------------|:----:|:-------:|
| `ignore-slot-bounds` | This spell will send errors in the console if the bounds of slots are not respected. This property can be set to true for the error to be ignored. | Boolean | `false` |
| `slot` | This property can be a pure integer of the slot, or it can be a string - a variable name. If it's a variable, the spell will set the selected slot to the target's value of the variable. | Integer for the slot,<br>Variable name, or<br>String expression |  |
