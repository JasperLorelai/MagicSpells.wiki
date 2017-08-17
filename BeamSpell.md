Qualified Name: com.nisovin.magicspells.spells.instant.BeamSpell

Parent: InstantSpell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spells/instant/BeamSpell.java)

Functionality: A ranged mechanic which shoots in a line that travels instantly to it's end destination.

Configuration:

`spell` the spell to cast on hit. Expects a string value and defaults to `null`, which will error.  
`beam-width` the hit radius of the beam. Expects an integer value and defaults to `2`.  
`y-offset` the starting position of the beam's trajectory according to the caster's location. Expects an integer value and defaults to `0`.  
`max-distance` the distance the beam will travel before dissipating. Expects an integer value and defaults to `0`.  
`interval` how often to play the spell's listed effects. Expects an integer value and defaults to `5`.

Example:

    LightBeam:
        spell-class: ".instant.BeamSpell"
        spell: LightBeamHit
        beam-width: 2
        y-offset: 0
        max-distance: 30
        interval: 1
