[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/VariableStringEqualsCondition.java)

[Modifier](Modifiers) condition: `variablestringequals`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` (checks caster's `modifiers`) |



# Description:

Passes if the player's string variable value matches the one specified.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `value`:
  - The value must be a string, with no space character. Value can be "null" to check for empty values.
  - **Since 4.0 Beta 13** it may also be a variable: `varName1:varName2`.
  - **Since 4.0 Beta 14** you may separate variables with `=` instead.
```yml
- variablestringequals [modifier action]
```



## [Section Format](Modifiers#string-format-condition) Options:

(Unsupported for now.)
