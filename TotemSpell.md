# Teleport Spell
#### Targeted spell that spawns an armor stand pulsing spells.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| helmet | Helmet. | air |
| chestplate | Chestplate. | air |
| leggings | Leggings. | air |
| boots | Boots. | air |
| hand | Item in off hand.| air |
| main-hand | Item in main hand. | air |
| y-offset | The vertical offset to place the totem. | 0 |
| interval | The time in ticks between each spellcast the totem makes. | 30 |
| total-pulses | How many times the totem should attempt to cast its spells before expiring. | 5 |
| cap-per-player | How many totems each player can have at once. | 10 |
| max-distance | The maximum amount of blocks the player can be from their totem before it vanishes. | 30 |
| gravity | Should gravity be applied to the armor stand? | false |
| visible | Should the armor stand be visible? | true |
| targetable | Should the armor stand be targetable? | true |
| only-count-on-success | If true, only succesfully casted spells (requiring targets, as an example) will count towards total-pulses. Useful in making trap-style spells. | false |
| str-at-cap | String message for if the player has the maximum amount of totems out already. | "You have too many effects at once." |
| totem-name | Name above the totem | "" |
| spells | The spells the totem should cast. Must be able to target a radius or the ground. | null |
| spell-on-break | The spell the totem should cast if it is broken. | "" |

Example:
````yaml
Totem:
    spell-class: ".targeted.TotemSpell"
    range: 3
    cooldown: 12
    permission-name: totem
    total-pulses: 2
    interval: 5
    max-distance: 500
    helmet: GLASS
    totem-name: "&6Totem of Pain"
    only-count-on-success: true
    str-at-cap: "You can only control 2 totems at once!"
    cap-per-player: 2
    spells:
        - AOE_TOTEM
AOE_TOTEM:
    spell-class: ".targeted.AreaEffectSpell"
    helper-spell: true
    permission-name: totem
    horizontal-radius: 10
    vertical-radius: 10
    can-target: players,nonplayers
    spells:
        - DOT_TOTEM
DOT_TOTEM:
    spell-class: ".targeted.DotSpell"
    helper-spell: true
    permission-name: totem
    delay: 5
    interval: 20
    duration: 200
    damage: 1
    prevent-knockback: true 
    can-target: players,nonplayers
````

