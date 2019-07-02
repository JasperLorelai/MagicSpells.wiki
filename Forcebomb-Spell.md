# Forcebomb Spell
#### Instant spell that causes a knockback effect beginning at the caster's location.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| radius | The radius of the area to deal knockback in. | 3 |  
| y-offset | The vertical offset to begin the knockback from. | 0 |
| pushback-force | The strength of the knockback effect. Can accept negative values which will pull people towards the caster instead. | 30 |
| additional-vertical-force | The additional knockback to apply vertically, rather than purely horizontal. | 15 |
| max-vertical-force | The maximum vertical velocity a target can get from this spell. | 15 |
| add-velocity-instead | Change the target's velocity in a similar fashion to how they'd be knocked back, rather than just knocking them away. | false |


Example:
````yaml
Forcebomb:
    spell-class: ".targeted.ForcebombSpell"
    can-cast-by-command: false
    range: 25
    radius: 15
    pushback-force: -30
    additional-vertical-force: 8
    max-vertical-force: 20
    dont-target-caster: true
    add-velocity-instead: false
````

