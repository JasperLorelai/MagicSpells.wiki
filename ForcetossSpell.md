# **ForcetossSpell**

### Description:

Targeted Spell. Throws your opponent.

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| horizontal-force | Horizontal force of the spell| 20 |
| vertical-force | Vertical force of the spell | 10 |
| damage | Damage of the spell | 0 |
| rotation | How much the target is rotated | 0 |
----

### Spell Default:

````yaml
Forcetoss: 
    spell-class: ".targeted.ForcetossSpell"
    name: Forcetoss
    cast-item: stick
    damage: 2
    rotation: 160
    veritcal-force: 13
    horizontal-force: 25
    cooldown: 15
    range: 12
    str-cast-target: "%a threw you into the air"
````