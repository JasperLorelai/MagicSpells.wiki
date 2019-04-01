# Lifewalk Spell
#### Buff spell that causes flowers and shrubbery to grow where you walk.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| tick-interval | How often, in ticks, the spell should update the caster's position to attempt to place more flowers and shrubs. | 15 |
| red-flower-chance | Percentage chance to spawn red flowers. | 15 |
| yellow-flower-chance | Percentage chance to spawn yellow flowers. | 15 |
| sapling-chance | Percentage chance to spawn saplings. | 5 |
| tallgrass-chance | Percentage chance to spawn tall grass. | 25 |
| fern-chance | Percentage chance to spawn ferns. | 15 |


Example:
````yaml
Lifewalk:
    spell-class: ".buff.LifewalkSpell"
    tick-interval: 15
    red-flower-chance: 20
    yellow-flower-chance: 10
    sapling-chance: 15
    tallgrass-chance: 15
    fern-chance: 15
    toggle: false
    duration: 15
````