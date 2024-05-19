[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/ItemCooldownEffect.java)

```yml
effect: itemcooldown
```



# Description:

Displays item cooldown (like the ender pearl cooldown).



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `duration` | In server ticks. | Integer | `20` |
| `item` |  | [Material type](https://jasperlorelai.eu/paperdocs/org/bukkit/Material.html#enum-constant-summary) | `"stone"` |
