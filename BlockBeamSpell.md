Qualified Name: com.nisovin.magicspells.spells.instant.BlockBeamSpell

Parent: InstantSpell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spells/instant/BlockBeamSpell.java)

Functionality: A ranged mechanic which shoots in a line that travels instantly to it's end destination, using a block effect.  

Configuration:

`spell` the spell to cast on hit. Expects a string value and defaults to `null`, which will error.  
`block-type` the block that will be used in the effect. Expects a block value and defaults to `iron_block` or `42`.  
`beam-width` the hit radius of the beam. Expects an integer value and defaults to `1`.  
`y-offset` the starting position of the beam's trajectory according to the caster's location. Expects an integer value and defaults to `0.5`.  
`remove-delay` the amount of time it takes for the block effect to disappear after cast. Expects an integer value and defaults to `40`.  
`rotation-x` the rotation of the block effect around the X-axis. Expects an integer value and defaults to `0`.  
`rotation-y` the rotation of the block effect around the Y-axis. Expects an integer value and defaults to `0`.  
`small` the size of the block effect. Expects a Boolean value and defaults to `false`.  
`use-hp-fix` will the armor stands posing as the blocks in this spell be unkillable. Expects a boolean value and defaults to `false`.  
`max-distance` the distance the beam will travel before dissipating. Expects an integer value and defaults to `20`.  
`interval` how often to play the spell's listed effects. Expects an integer value and defaults to `1`.  

Example:

    StoneBeam:
        spell-class: ".instant.BlockBeamSpell"
        spell: StoneBeamHit
        block-type: 4
        max-distance: 20
        hit-radius: 1
        remove-delay: 20
        interval: 1
        y-offset: 0.5
        rotation-x: 0
        rotation-y: 0
        small: false
        use-hp-fix: true
