# Pulser Spell
#### Targeted spell that creates a block at the targeted location, which then casts spells.
| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| y-offset | The vertical offset to place the pulser block. | 0 |
| total-pulses | How many times the pulser should attempt to cast its spells before expiring. | 5 |
| interval | The time in ticks between each spellcast the pulser makes. | 30 |
| cap-per-player | How many pulsers each player can have at once. | 10 |
| max-distance | The maximum amount of blocks the player can be from their pulser block before it vanishes. | 30 |
| block-type | The type of block the pulser will be. | diamond_block |
| unbreakable | Whether the pulser should be able to be broken. | false |
| only-count-on-success | If true, only succesfully casted spells (requiring targets, as an example) will count towards total-pulses. Useful in making trap-style spells. | false |
| spells | The spell the pulser should cast. Must be able to target a radius or the ground. | null |
| spell-on-break | The spell the pulser should cast if it is broken. | null |
| str-at-cap | String message for if the player has the maximum amount of pulsers out already. | "You have too many effects at once." |


Example:
````yaml
HunterTrap:
    spell-class: ".targeted.PulserSpell"
    cooldown: 12
    range: 3
    total-pulses: 2
    interval: 5
    can-cast-by-command: false
    max-distance: 500
    only-count-on-success: true
    str-modifier-failed: "The trap can only be placed below your feet!"
    str-at-cap: "You can only control 2 traps at once!"
    cap-per-player: 2
    block-type: "171:15"
    modifiers:
        - pitchabove 70 required
    spells:
        - trapAoe
trapAoe:
    spell-class: ".targeted.AreaEffectSpell"
    horizontal-radius: 2
    vertical-radius: 1
    target-players: true
    spells:
          - trapEntomb
trapEntomb:
    spell-class: ".targeted.EntombSpell"
    range: 10
    tomb-block-type: 30
    tomb-duration: 1.5
````

