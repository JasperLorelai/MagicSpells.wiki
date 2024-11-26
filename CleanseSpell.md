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
| `remove` | List of [spell cleansers](#spell-cleansers) or [status effects](#other-cleansers) to remove. | String List | `[fire, hunger, poison, wither]` |


## Spell Cleansers:

Formatted by `(type):(filter)`:
- The `type` can be:
  - `buff`
  - `dot`
  - `levitate`
  - `loop`
  - `orbit`
  - `silence`
  - `stun`
  - `totem` (**Since 4.0 Beta 13 patch 1**)
- The `filter`:
  - **Before 4.0 Beta 14** you can only list either a singular spell (e.g. `stun:stunName`) or `*` for all spells of the type (e.g. `stun:*`).
  - **Since 4.0 Beta 14** you can use a [String Spell Filter](Spell-Filter#legacy-string) (e.g. `buff:*`, `buff:#orbitEffects,wing_effects`).


## Other cleansers:

- `fire`
- `freeze` (**Since 4.0 Beta 14**)
- [Potion effects](Registry#potion-effect-type)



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



---
<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2><i>Magic without writing Java</i></h2>
    <h6><i>This is just some padding so that the header linking experience is better.</i></h6>
    <br>
    <img src="https://files.jasperlorelai.eu/magicspells/images/readme_icon.png" alt="MagicSpells Icon">
    <hr>
</div>
