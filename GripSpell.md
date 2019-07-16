# **GripSpell**

### Description:
Targeted spell. Teleports the targeted entity to your location.

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| relative-offset | Relative offset of the teleport location. | 1,1,0 |
| str-cant-grip | Message sent to the caster when the target cannot be teleported. | "" |
| y-offset | Height offset of the teleport location. (overrides relative-offset) | 0 |
| location-offset | Forward offset of the teleport location. (overrides relative-offset) | 0 |

### Spell Default:

````yaml
grip1:
    spell-class: ".targeted.GripSpell"
    range: 100
    can-target: players,nonplayers
    relative-offset: 5,1,0
    str-cant-grip: "Cant teleport your target there!"
````