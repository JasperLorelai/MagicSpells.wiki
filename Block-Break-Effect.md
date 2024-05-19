[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/BlockBreakEffect.java)

```yml
effect: blockbreak
```

> [!WARNING]
> Introduced in 4.0 Beta 13.



# Description:

Block break cracking.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `range` | Display range. | Integer | `32` |
| `stage` | Breaking stages follow the interval `[0,9]`, and values outside that range reset the cracking overlay. | Integer | `0` |
