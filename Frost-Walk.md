# Frostwalk spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/FrostwalkSpell.java)

#### Buff spell that turns water source blocks beneath the caster into ice, similar to frost walker enchant, only customizable size.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| size | The size of the circle that freezes. | 2 |
| leave-frozen | Whether to make the ice the caster creates permanent. | false |


Example:
````yaml
Frostwalker:
    spell-class: ".buff.FrostwalkSpell"
    size: 2
    leave-frozen: true
    duration: 5
````