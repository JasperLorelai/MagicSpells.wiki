Generic Damage spell that deals direct damage to the target.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| damage | How much damage should be dealt | 4.0 |  
| spell-damage-type | Damage type, This is a made up Variable that can be used with the resist spell(Not Needed) | Empty | 
| ignore-armor | Whether or not the spell should ignore any armor that the player is wearing, ignores resistance as well | false |
| check-plugins | Checks if plugins are enabled for certain things | true |
| try-avoiding-anticheat-plugins | Bypasses Anti-Cheat if necessary | false | 
| damage-type | Type of damage that is inflicted on the enemy | ENTITY_ATTACK | 
| damage-expression | Deals Additional damage? | null |  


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
    spell-damage-type: Normal
    range: 15
    ignore-armor: false
    obey-los: true
    target-players: true
    check-plugins: true
    cost:
        - mana 10
    str-cost: 10 mana
    str-no-target: No target found.
````