# Fireball Spell
#### Instant spell that launches a fireball from the player.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| require-entity-target | Whether or not to require a target. | false |  
| damage-multiplier | How much damage the fireball should do. Not a set number, actual amount of damage scales exponentially with the number. | 0 | 
| explosion-size | How large the explosion should be. Typical use won't require a number higher than 3. | 0 |
| small-fireball | If true, will use a blaze fireball instead of a ghast fireball. | false |
| no-explosion-effect | Whether to completely disable the resulting explosion from the fireball. | true |
| no-explosion-damage | How much damage to do if the explosion has been disabled. | 5 |
| no-explosion-damage-range | The area to deal the damage of the no-explosion-damage option. | 3 |
| no-fire | Whether the fireball should cause fires where it hits. | false |
| relative-cast-position-offset | The offset of the fireball relative to the caster. | 0,0,0 |
| use-relative-cast-location-offset | Whether or not to use relative cast position. | false |
| absolute-cast-position-offset | The offset to use from the caster(?). | 0,0,0 |
| do-offset-targeting-corrections | Whether to correct the targeting when using offset. | true |
| gravity | Whether or not to apply gravity to the fireball. | false |

Example:
````yaml
Fireball:
    spell-class: ".targeted.FireballSpell"
    can-cast-by-command: false
    cooldown: 0.3
    str-on-cooldown: ""
    range: 64
    cost:
        - mana 20
    str-cost: 20 mana
    require-entity-target: false
    obey-los: true
    target-players: true
    damage-multiplier: 2
    small-fireball: false
    no-fire: false
    no-explosion: false
    no-explosion-effect: false
    no-explosion-damage: 20
    no-explosion-damage-range: 3
````

