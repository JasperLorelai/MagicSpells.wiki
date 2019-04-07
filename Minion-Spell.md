# Minion Spell
#### Buff spell that summons a minion bound to the caster.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| mob-chances | A list of the possible types of mobs this minion spell should summon. Can include a percentage chance. See example below. | null |
| potion-effects | A list of potion effects to apply to the summoned minion. | null |
| attributes | A list of attributes to apply to the summoned minion. See example below for formatting. | null |
| main-hand | The item to be held in the minion's main hand. | "" |
| off-hand | The item to be held in the minion's off hand. | "" |
| helmet | The armor piece to show up in the helmet slot. | "" |
| helmet | The armor piece to show up in the helmet slot. | "" |


Example:
````yaml
dot:
    spell-class: ".targeted.DotSpell"
    damage: 1
    interval: 5
    duration: 60
    prevent-knockback: true
````

