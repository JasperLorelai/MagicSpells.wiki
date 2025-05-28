[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/SwingHandEffect.java)

```yml
effect: swinghand
```

> [!WARNING]
> Introduced in 4.0 Beta 17.



# Description:

Force an entity to swing one of their hands.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `hand` |  | `mainhand` or `offhand` | `mainhand` |



# Example:

```yml
swing_hand:
    spell-class: ".instant.DummySpell"
    effects:
        swing:
          position: caster
          effect: swinghand
```
