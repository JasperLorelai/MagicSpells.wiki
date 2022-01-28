# **EntombSpell**

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/EntombSpell.java)

Targeted Spell. Entombs the target

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| block-type | Block used for the tomb. | glass |
| duration | Duration of the entomb (in ticks). | 20 |
| allow-breaking | If the target is allowed to break tomb. | true |
| close-top-and-bottom | Determines if the top and bottom of the tomb is open or not. .| true |
| block-destroy-message | Message to send when someone tries to break the entomb. | "" |

### Spell Default:

````yaml
Entomb: 
    spell-class: ".targeted.EntombSpell"
    name: Entomb
    cast-item: stick
    cooldown: 20
    allow-breaking: false
    block-type: stone
    duration: 120
    str-cast-target: "%a has entombed you."
````