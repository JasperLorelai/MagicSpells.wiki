[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/ActionBarTextEffect.java)

```yml
effect: actionbartext
```



# Description:

Shows a message on your action bar.



# Configuration:

| Option | Description | Default Value |
|--------|-------------|---------------|
| `message` | Text to display. Supports color code and variable replacement. | null |
| `broadcast` | Defines if this message should be broadcast to all players. | false |



# Example:

```yaml
actionbar:
    spell-class: ".instant.DummySpell"
    effects:
        eff1:
            position: caster
            effect: actionbartext
            message: "&6&lThis is a test message!"
            broadcast: false
```
