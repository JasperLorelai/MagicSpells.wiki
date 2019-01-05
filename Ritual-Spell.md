Instant spell. The ritual spell allows you to create spells that must be cast by more than one person. It works well for spells that might be normally too powerful. A person casts the spell to begin the ritual, then anyone nearby can right click on the caster to join the ritual. Movement by any participant will interrupt the ritual. Once the ritual is complete, if there were enough participants the spell will be activated. This spell does nothing on its own, it just casts another spell upon completion.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| ritual-duration | The duration of the ritual, in server ticks. | 200 |
| req-participants | The number of ritual participants required for the ritual to be successful. | 3 |
| need-spell-to-participate | Whether a participant needs to know the spell to participate in the ritual. | false |
| show-progress-on-exp-bar | Whether to show the ritual's progress on the experience bar. | true |
| charge-reagents-immediately |	If this is true, the reagents for the spell will be removed from the caster at the beginning of the ritual. If this is false, they will be removed at the end, and only if the spell was successful. | true |
| set-cooldown-immediately | If this is true, the cooldown for the spell will begin at the beginning of the ritual. If this is false, the cooldown will not start until the end of the ritual, and only if the spell was successful. |	true |
| set-cooldown-for-all | If this is true, all players who participate in the ritual will have their cooldown set for the ritual spell as well. |	true |
| spell | The internal name of the spell to cast when the ritual is complete. |	(none) |
| tick-interval | How often the ritual updates, in server ticks. This affects how often the experience bar updates and how often it checks for player movement. | 5 |
| effect-interval | How often to apply spell effects, in server ticks. This should be a multiple of tick-interval to work properly. | 20 |
| str-ritual-joined | Message sent to someone who joins an already-started ritual. | (empty) |
| str-ritual-success | Message sent to all participants when the ritual is successful. | (empty) |
| str-ritual-interrupted | Message sent to all participants when the ritual is interrupted by movement. | (empty) |
| str-ritual-failed | Message sent to all participants when the ritual completes but fails (not enough participants). | (empty) |

Example:
````yaml
summonhelper:
    spell-class: ".targeted.SummonSpell"
    require-acceptance: true
    max-accept-delay: 90
    accept-command: accept
    str-no-target: Player not found.
    str-summon-pending: You are being summoned! Type /accept to teleport.
    str-summon-accepted: You have been summoned.
    str-summon-expired: The summon has expired.
summon:
    spell-class: ".instant.RitualSpell"
    description: Summon another player to your position. This ritual requires 3 participants.
    name: summon
    cooldown: 300
    ritual-duration: 200
    req-participants: 3
    need-spell-to-participate: false
    show-progress-on-exp-bar: true
    charge-reagents-up-front: false
    spell: summonhelper
    cost:
        - 331 5
    str-cost: 5 redstone dust
    str-cast-self: You begin a summoning ritual.
    str-cast-others: "%a has begun a summoning ritual. Right-click to participate."
    str-ritual-joined: You have joined the summoning ritual.
    str-ritual-success: The summoning ritual is a success!
    str-ritual-interrupted: The summoning ritual has been interrupted.
    str-ritual-fail: The summoning ritual has failed.
````