Spell used to create walls.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| take-type | What should be taken from your target: health, mana, hunger, experience | health |  
| take-amt | amount to take from target | 2 |  
| give-type | what should be given to the caster | health |  
| give-amt | The amount to give to the caster. | 2 |  
| show-spell-effect | Whether to show the animated smoke moving from target to caster. | true |  
| animation-speed | The speed of the spell effect. A smaller number is faster. | 2 |
| instant | If this is true, the caster will receive the effects (health, mana, etc) instantly. If this is false, they will not receive the effects until the animation reaches them. | true |  
| ignore-armor | ignores armor. | true |  
| obey-los | Whether to obey line-of-sight restrictions. | true |  
| target-players | can it target players | false |  
| check-plugins | Whether to attempt to check other plugins for PvP restrictions. | true |  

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
   obey-los: true
   target-players: false
   check-plugins: true
   cost:
       - mana 10
   str-cost: 10 mana
   str-cast-self: You drain life from your enemy.
   str-no-target: No target found.
````