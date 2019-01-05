Projectile Spell that shoots a normal entity projectile.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| projectile |	The type of projectile. Options are arrow, snowball, egg, and enderpearl. For more information, see below. | arrow |
| velocity | The velocity of the projectile. Leaving it at 0 will use the default velocity. | 0 |
| apply-spell-power-to-velocity | Whether to apply the Spell Power for this spell to the velocity. | false |
| horizontal-spread | Increases projectile 'spread' (decreases accuracy) horizontally. | 0 |
| vertical-spread | Increases projectile 'spread' (decreases accuracy) vertically. | 0 |
| require-hit-entity | Whether the projectile must hit an entity in order to cause its effects. | false |
| cancel-damage | Whether to cancel normal projectile damage. | true |
| remove-projectile | Whether to remove the projectile once it has landed. | true |
| target-players | Whether this spell is allowed to hit players. | false |
| allow-target-change |	Whether the targeted entity can be changed (for example, the reflect spell will attempt to change the target to the caster instead). | true |
| max-distance | The max distance the projectile can be fired before the spell effects are not allowed. Setting this to 0 means infinite distance. | 0 |
| spells | A list of spells to trigger when the projectile lands. | (none) |
| aoe-radius |	If this is greater than 0, the spell will act as an area of effect spell instead. Rather than casting the spell(s) at the landing location of the projectile, it will cast the spell(s) on every entity in this range. | 0 |

**Projectile Type**
* Arrow
* Snowball
* Egg
* Enderpearl = The enderpearl cannot be used to hit other entities, only the ground.
* (item) = It can only be used to hit the ground and players.



Example:
````yaml
explosivearrow:
    spell-class: ".instant.ProjectileSpell"
    name: explosivearrow
    spell-icon: arrow
    description: Cause an explosion where an arrow lands
    cast-item: blaze_rod
    cooldown: 30
    projectile: arrow
    velocity: 0
    require-hit-entity: false
    cancel-damage: true
    remove-projectile: true
    max-distance: 25
    spells: [explode]
    cost:
        - mana 25
    str-cost: 25 mana, 1 gunpowder, and 1 arrow
    str-cast-self: You fire an explosive arrow.
````