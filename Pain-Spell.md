Generic Damage spell that deals direct damage to the target.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| spell-damage-type | Damage type, This is a made up Variable that can be used with the resist spell. (not needed) | "" | 
| damage-type | Type of damage that is inflicted on the enemy. | ENTITY_ATTACK | 
| damage | How much damage should be dealt. | 4 |  
| ignore-armor | Whether or not the spell should ignore any armor that the player is wearing, ignores resistance as well. | false |
| check-plugins | Checks if plugins are enabled for certain things. | true |
| avoid-damage-modification | Should the spell avoid damage modification? | false | 
| try-avoiding-anticheat-plugins | Bypasses Anti-Cheat if necessary. | false | 
  
Example:
````yaml
pain:
    spell-class: ".targeted.PainSpell"
    name: pain
    spell-icon: bone
    description: Cause your enemy pain.
    cast-item: blaze_rod
    cooldown: 5
    damage: 4
    range: 15
    ignore-armor: false
    can-target: players,monsters
    check-plugins: true
    cost:
        - mana 10
        - health 1
    str-cost: 10 mana and a half heart
    str-no-target: No target found.
````