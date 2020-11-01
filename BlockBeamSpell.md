Qualified Name: com.nisovin.magicspells.spells.instant.BlockBeamSpell

Parent: InstantSpell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/instant/BlockBeamSpell.java)

Functionality: A ranged mechanic which shoots in a line that travels instantly to its end destination, using a block effect.  

Configuration:

| Option | Description | Default Value |  
| ------ | ----------- | ------------- |  
| block-type | Type of the block used in the spell | stone |
| relative-offset | Modifies the start location of the beam by the defined vector. | 0,0.5,0 |
| target-relative-offset | Modifies the entity target location of the beam by the defined vector. | 0,0.5,0 |
| remove-delay | Delay before removing the blocks | 40 | 
| health | Health of each block | 2000 | 
| hit-radius | Radius around the beam that will be collided with. | 2 | 
| max-distance | Max distance it will travel before removal. | 30 |
| vertical-hit-radius | Radius of the vertical collision. | 2 | 
| gravity | How fast the beam falls, roughly in blocks per travelled distance. | 0 |
| y-offset | Starting position of the beam according to caster's location. (Overrides relative-offset) | 0 |
| interval | How often it will play the spell's listed effects in ticks. | 1 |
| rotation | Rotation of the beam over time and distance to the degree given. | 0 | 
| rotation-x | Rotation of the beam around its x-axis | 0 | 
| rotation-y | Rotation of the beam around its y-axis | 0 | 
| rotation-z | Rotation of the beam around its z-axis | 0 | 
| beam-vert-offset | Starting position vertically. | 0 |
| beam-horiz-offset | Starting position horizontally. | 0 |  
| small | Whether the blocks should be smaller. | false | 
| use-hp-fix | Whether to use the hp fix. | false | 
| change-pitch | Whether to change start location's pitch. | true | 
| stop-on-hit-entity | Should the beam stop itself when it hits an entity? | false |
| stop-on-hit-ground | Should the beam stop itself when it hits the ground? | false |   
| spell | The spell cast on hit. | "" | 
| spell-on-end | The spell cast on beam's end position. | "" | 
| spell-on-hit-ground | The spell cast when the beam hits the ground. | "" | 

Example:

    StoneBeam:
        spell-class: ".instant.BlockBeamSpell"
        spell: StoneBeamHit
        block-type: stone
        max-distance: 20
        hit-radius: 1
        remove-delay: 20
        interval: 1
        y-offset: 0.5
        rotation-x: 0
        rotation-y: 0
        small: false
        use-hp-fix: true
