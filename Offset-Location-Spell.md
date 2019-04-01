# Offset Location Spell
#### Targeted spell that casts other targeted spells at an offset.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| relative-offset | The offset to use relative to the player. | 0,0,0 |
| absolute-offset | A hard offset related to the player's coordinates, not where they're looking. | 0,0,0 |
| spells | List of spells to cast at an offset. | null |


Example:
````yaml
Meteor:
    spell-class: ".TargetedMultiSpell"
    require-entity-target: false
    spells:
        - OffsetLocation
OffsetLocation:
    spell-class: ".targeted.OffsetLocationSpell"
    relative-offset: 0,10,0
    spells:
        - MateralizeMagma
MaterializeMagma:
    spell-class: ".targeted.MaterializeSpell"
    block-type: magma
    falling: true
    apply-physics: true
    play-break-effect: true
````

