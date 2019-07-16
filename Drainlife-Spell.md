Spell used to drain resources from the target.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| take-type | What should be taken from your target: health, mana, hunger, experience. | health |  
| take-amt | Amount to take from target. | 2 |  
| give-type | What should be given to the caster. | health |  
| give-amt | The amount to give to the caster. | 2 |  
| animation-speed | The speed of the spell effect. A smaller number is faster. | 2 |
| instant | If this is true, the caster will receive the effects (health, mana, etc) instantly. If this is false, they will not receive the effects until the animation reaches them. | true | 
| ignore-armor | Ignores armor. | true | 
| check-plugins | Whether to attempt to check other plugins for PvP restrictions. | true | 
| show-spell-effect | Whether to show the animated smoke moving from target to caster. | true |  
| avoid-damage-modification | Whether the damage of this spell shouldn't be modified by any spells. | true | 
| spell-on-animation | Spell to cast when the animation reaches the caster. | "" |


Example:
````yaml
drainlife:
    spell-class: ".targeted.DrainlifeSpell"
    name: drainlife
    spell-icon: ghast_tear
    description: Drain life from your enemy and give it to you.
    cast-item: blaze_rod
    cooldown: 5
    range: 15
    take-type: health
    take-amt: 2
    give-type: health
    give-amt: 2
    animation-speed: 2
    ignore-armor: false
    instant: false
    can-target: players,monsters
    check-plugins: true
    cost:
        - mana 10
    str-cost: 10 mana
    str-cast-self: You drain life from your enemy.
    str-no-target: No target found.
    effects:
        eff1:
            position: special
            effect: particles
            height-offset: 1
            particle-name: redstone
            color: FF0000
            horiz-spread: 0.25
            vert-spread: 0.25
            count: 10
````