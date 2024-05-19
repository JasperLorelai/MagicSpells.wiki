[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/instant/ConfusionSpell.java)

```yml
spell-class: ".instant.ConfusionSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

Instant spell. Causes nearby monsters to attack each other.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `radius` | The radius of the spell. | Double | `10` |
| `power-affects-radius` | **Since 4.0 Beta 13** Defines expression evaluation behaviour. | Boolean | `true` |



# Example:

```yml
confusion:
  spell-class: ".instant.ConfusionSpell"
  description: Cause nearby monsters to attack each other.
  cast-item: stick
  cooldown: 20
  radius: 10
  cost:
    - mana 30
  str-cost: 30 mana
  str-cast-self: You cause nearby monsters to become confused and attack each other.
```
