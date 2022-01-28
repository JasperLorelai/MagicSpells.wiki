# **SlimeSizeSpell**

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/SlimeSizeSpell.java)

### Description:

Targeted Spell. Sets slime's size.

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| size | Sets the slime's size by this value. | =5 |
| min-size | Minimum size. | 0 |
| max-size | Maximum size | 20 |

### Spell Example:

````yaml
slime: 
    spell-class: ".targeted.SlimeSizeSpell"
    cast-item: stick
    cooldown: 15
    size: =2
````