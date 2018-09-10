# **EntombSpell**

### Description:

Targeted Spell. Entombs the target

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| entomb-duration | Duration of the entomb| 20 |
| allow-breaking | If the target is allowed to break tomb| true |
| close-top-and-bottom | Determines if the top and bottom of the tomb is open or not| true |
| tomb-block-type | Block used for the tomb| glass |
| block-destroy-message | Message to send when someone tries to break the entomb | "" |

### Spell Default:

````yaml
Entomb: 
    spell-class: ".targeted.EntombSpell"
    name: Entomb
    cast-item: stick
    cooldown: 20
    allow-breaking: false
    tomb-block-type: stone
    entomb-duration: 6
    str-cast-target: "%a has entombed you."
````