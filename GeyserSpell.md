# **GeyserSpell**

### Description:
Targeted spell. Create a geyser that shoots your enemy into the air.


### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| geyser-type| The block used in the geyser | water |
| animation-speed| The animated speed of the geyser | 2 |
| velocity| Speed of the geyser | 4 |

----

### Spell Default:

````yaml
Geyser:
    spell-class: ".targeted.GeyserSpell"
    name: Geyser
    cast-item: blaze_rod
    range: 12
    damage: 3
    velocity: 10
    animation-speed: 2
    geyser-height: 4
    geyser-type: water    
    target-players: true
````