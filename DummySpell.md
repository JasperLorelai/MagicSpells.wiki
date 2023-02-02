# Dummy Spell
These spells have no exclusive configuration options but can be used in a variety of ways because of that.
For example, using the "instantdummyspell" to change a [variable](http://magicspells.site.nfoservers.com/forums/discussion/7/tutorial-variables-i-introduction).

Variable Example:
```yaml
variablechangedummyspell:
    spell-class: ".instant.DummySpell"
    variable-mods-cast:
        - variable +1
```
This is handy because it changes the variable and has no other effects on the player or it's surroundings, a nifty way to optimise your spell!

Type Examples:
```yaml
instantdummyspell:
    spell-class: ".instant.DummySpell"
```
```yaml
buffdummyspell:
    spell-class: ".buff.DummySpell"
    duration: 20
    toggle: false
```
```yaml
targeteddummyspell1:
    spell-class: ".targeted.DummySpell"
```