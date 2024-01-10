[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/CleanseSpell.java)

```yml
spell-class: ".targeted.CleanseSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Removes debuffs/buffs and Spells like buffs, stuns, etc.



# Configuration:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `remove` | List of spells or [status effects](Other-Data-Types#potion-effect-type) to remove. | String List | `[fire, hunger, poison, wither]` |

* To remove spells use those prefixes:
  * `dot:spellName`
  * `stun:spellName`
  * `buff:spellName`
  * `loop:spellName`
  * `orbit:spellName`
  * `silence:spellName`
  * `levitate:spellName`
  * `totem:spellName` - **Since 4.0 Beta 13 patch 1**
* If you want to remove all spells of a certain type use `*` instead of the spell name.



# Example:

```yml
cleanse:
    spell-class: ".targeted.CleanseSpell"
    cast-item: stick
    cooldown: 10
    target-self: true
    remove:
        - fire
        - slowness
```
