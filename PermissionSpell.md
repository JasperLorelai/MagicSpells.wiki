[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/PermissionSpell.java)

> This spell extends its options from [[Instant Spell]].
```yml
spell-class: ".PermissionSpell"
```



# Description:

Temporarily grants the caster the configured permission node.



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `duration` | The duration, in ticks, the player will receive the permission for. | Integer | `0` | `true` |
| `permission-nodes` | A list of permission nodes to grant to the caster. | String List |  | `false` |



# Example:

```yml
permission:
  spell-class: ".PermissionSpell"
  duration: 100
  permission-nodes:
    - magicspells.grant.*
```
