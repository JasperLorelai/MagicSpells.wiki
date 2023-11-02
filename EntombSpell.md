[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/EntombSpell.java)

```yml
spell-class: ".targeted.EntombSpell"
```



# Description:

Targeted Spell. Entombs the target.



# Configuration:

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `block-type` | [Block data](Other-Data-Types#block-data) used for the tomb. | String | `"glass"` | `true` |
| `duration` | Duration of the entomb (in ticks). | Integer | `20` | `true` | `true` |
| `power-affects-duration` | **Since Beta 13.** | Boolean | `true` | `true` |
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
