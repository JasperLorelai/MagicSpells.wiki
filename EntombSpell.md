[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/EntombSpell.java)

```yml
spell-class: ".targeted.EntombSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# [Spell Effect Positions](Spell-Effects#effect-positions):

* `special` - Plays the effect at the center of every block making up the tomb when the tomb is placed.
* `blockdestruction` - Plays the effect at the center of every block making up the tomb when the spell ends.



# Description:

Targeted Spell which entombs the target.



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `block-type` | [Block data](Other-Data-Types#block-data) used for the tomb. | String | `"glass"` | `true` |
| `duration` | Duration of the entomb (in ticks). | Integer | `20` | `true` |
| `power-affects-duration` | **Since 4.0 Beta 13.** | Boolean | `true` | `true` |
| `allow-breaking` | If the target is allowed to break the tomb. | Boolean | `true` | `false` |
| `close-top-and-bottom` | Determines if the top and bottom of the tomb are open or not. | Boolean | `true` | `true` |
| `block-destroy-message` | Message to send when someone tries to break the entomb. | String |  | `false` |



# Example:

```yml
Entomb: 
    spell-class: ".targeted.EntombSpell"
    name: Entomb
    cast-item: stick
    cooldown: 20
    allow-breaking: false
    block-type: stone
    duration: 120
    str-cast-target: "%a has entombed you."
```
