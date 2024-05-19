[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/LocationSpell.java)

> This spell extends its options from [[Instant Spell]].
```yml
spell-class: ".LocationSpell"
```



# Description:

The Location Spell casts another spell at a configured location. Rather than use the caster's position or where they are looking, this spell will **always** cast at the configured location and cannot be redirected.



# Configuration:

**Since 4.0 Beta 14** `location` supports dynamic values through [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `location` | The location at which the spell will be cast, written as `worldname,x,y,z,yaw,pitch`. `yaw` and `pitch` are optional. | String | `"world,0,0,0"` |
| `spell` | The [sub-spell](Spell-chaining#sub-spells) to cast at the configured location. | String |  |



# Example:

```yml
location:
  spell-class: ".LocationSpell"
  location: world,0,0,0
  spell: blink
```
