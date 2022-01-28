[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/SpawnTntSpell.java)

A targeted spell that spawns tnt at the target location.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| fuse | Fuse time (in ticks). | 20 |
| velocity | Velocity of the tnt. | 0 |
| up-velocity | Up velocity of the tnt. | 0 |
| cancel-gravity | Should the tnt cancel gravity? | false |
| cancel-explosion | Should the tnt cancel its explosion? | false |
| prevent-block-damage | Prevent block damage? | false |
| spell | Spell to cast at the tnt's explode location. | "" |

Example:
````yaml
tnt:
    spell-class: ".targeted.SpawnTntSpell"
    range: 20
    fuse: 40
    velocity: 0
    preven-block-damage: true
````