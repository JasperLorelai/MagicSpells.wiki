# **RotateSpell**

### Description:

Targeted Spell. Rotates the target.

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| random | The target rotates in a random direction | false |
| rotation | Amount of degrees the target rotates in | 10|

### Spell Default:

````yaml
Rotate: 
    spell-class: ".targeted.RotateSpell"
    name: Rotate
    cast-item: stick
    cooldown: 15
    random: true
````