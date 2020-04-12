Qualified Name: com.nisovin.magicspells.spells.instant.BeamSpell

Parent: InstantSpell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/instant/BeamSpell.java)

Functionality: A ranged mechanic which shoots in a line that travels instantly to its end destination.

Configuration:

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| relative-offset | Modifies the start location of the beam by the defined vector. | 0,0.5,0 |
| target-relative-offset | Modifies the entity target location of the beam by the defined vector. | 0,0.5,0 |
| hit-radius | Radius around the beam that will be collided with. | 2 | 
| max-distance | Max distance it will travel before removal. | 30 |
| vertical-hit-radius | Radius of the vertical collision. | 2 | 
| y-offset | Starting position of the beam according to caster's location. (Overrides relative-offset) | 0 |
| gravity | How fast the beam falls, roughly in blocks per traveled distance. | 0 |
| interval | How often it will play the spell's listed effects in ticks. | 1 |
| rotation | Rotation of the beam over time and distance to the degree given. | 0 |  
| beam-vert-offset | Starting position vertically. | 0 |
| beam-horiz-offset | Starting position horizontally. | 0 |  
| change-pitch | Whether to change start location's pitch. | true | 
| stop-on-hit-entity | Should the beam stop itself when it hits an entity? | false |
| stop-on-hit-ground | Should the beam stop itself when it hits ground? | false |   
| spell | The spell cast on hit. | "" | 
| spell-on-end | The spell cast on beam's end position. | "" | 
| spell-on-travel | The spell cast on each block along the beam's length | "" |
| spell-on-hit-ground | The spell cast when the beam hits ground. | "" | 

Example:
````yaml
LightBeam:
    spell-class: ".instant.BeamSpell"
    spell: LightBeamHit
    beam-width: 2
    y-offset: 0
    max-distance: 30
    interval: 1
````