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


## Spell Cleansers:

* **Before 4.0 Beta 14** you can only list either a singular spell (e.g. `stun:stunName`) or all spells of the type (e.g. `stun:*`).
* **Since 4.0 Beta 14** you can use a [String Spell Filter](Spell-Filter#string) (e.g. `buff:*`, `buff:#orbitEffects,wing_effects`).
* List:
  - `buff`
  - `dot`
  - `levitate`
  - `loop`
  - `orbit`
  - `silence`
  - `stun`
  - `totem` (**Since 4.0 Beta 13 patch 1**)


## Other cleansers:

List:
  - `fire`
  - `freeze` (**Since 4.0 Beta 14**)
  - [Potion type](https://jasperlorelai.eu/paperdocs/org/bukkit/potion/PotionEffectType.html#field-summary)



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
