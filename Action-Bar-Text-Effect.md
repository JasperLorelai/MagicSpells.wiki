[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/ActionBarTextEffect.java)

```yml
effect: actionbartext
```



# Description:

Shows a message on your action bar.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `message` |  | [Rich Text](Expression#rich-text) |  |
| `broadcast` | Defines if this message should be broadcast to all players. | Boolean | `false` |



# Example:

```yml
actionbar:
    spell-class: ".instant.DummySpell"
    effects:
        eff1:
            position: caster
            effect: actionbartext
            message: "&6&lThis is a test message!"
            broadcast: false
```
