Qualified Name: com.nisovin.magicspells.spells.instant.BeamSpell

Parent: InstantSpell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spells/instant/BeamSpell.java)

Functionality: A ranged mechanic which shoots in a line that travels instantly to it's end destination.

Configuration:

`spell` the spell to cast on hit. Expects a string and defaults to `null`, which will error.  
`hit-radius` the hit radius of the beam. Expects a double and defaults to `2`.  
`vertical-hit-radius` the hit radius of the beam. Expects a double and defaults to `2`.  
`y-offset` the starting position of the beam's trajectory according to the caster's location. Expects an integer and defaults to `0`.  
`rotation` the rotation of the beam over time and distance to the degree given. Expects a float and defaults to `0`.  
`beam-horiz-offset` the starting position of the projectile horizontally. Expects a float and defaults to `0`.  
`beam-vert-offset` the starting position of the projectile vertically. Expects a float and defaults to `0`.  
`max-distance` the distance the beam will travel before dissipating. Expects an integer and defaults to `0`.  
`interval` how often to play the spell's listed effects. Expects an integer and defaults to `5`.

Example:

    LightBeam:
        spell-class: ".instant.BeamSpell"
        spell: LightBeamHit
        beam-width: 2
        y-offset: 0
        max-distance: 30
        interval: 1
