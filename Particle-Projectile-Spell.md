Projectile Spell that shoots particles.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| projectile-velocity | How fast the projectile moves, roughly in blocks per second. | 10 |  
| projectile-horiz-offset [v3.2] | An offset of the direction the projectile moves horizontally, in degrees. | 0 |  
| projectile-vert-offset [v3.2] | An offset of the direction the projectile moves vertically, in tangent values. | 0 |  
| projectile-gravity | How fast the projectile falls, roughly in blocks per second. | 0.25 |  
| projectile-spread | Effectively the opposite of accuracy. A higher number means less accurate. | 0 |  
| power-affects-velocity | Whether the spell power affects the velocity of the projectile. | true |  
| relative-offset | The relative x,y,z offset of the projectile separated by commas. | 0,0,0 |
| hug-surface | Whether this projectile should hug the surface rather than follow an arc. If this is true, the projectile-gravity will be ignored. | false |  
| height-from-surface | If hug-surface is true, this controls how high off the ground the projectile is. | 0.6 |  
| tick-interval | How often to play the particle effect. It will play every X ticks. | 2 |  
| special-effect-interval | How often to play the “special” spell effect. This is based on tick-interval (meaning multiply the two together to get how often the effect will play in game ticks) | 0 |  
| spell-interval | Used with the hit-air-during option. | 20 |  
| particle-name | The type of particle effect. | reddust |  
| particle-speed | The speed of the individual particles in the effect. Also sometimes changes other things, depending on the effect. | 0.3 |  
| particle-count | How many particles in the effect. | 15 |  
| particle-horizontal-spread | How far apart particles are spread horizontally in the effect. | 0.3 |  
| particle-vertical-spread | How far apart particles are spread vertically in the effect. | 0.3 |  
| max-distance | The maximum distance this particle is allowed to travel. | 15 |  
| max-duration | The maximum duration this particle is allowed to exist. | 15 |  
| hit-radius | How far from the center of the particle to look for entities to hit. | 1.5 |  
| vertical-hit-radius | How far vertically from the center of the particle to look for entities to hit. | 1.5 |  
| render-distance | How far away the projectile should be rendered. This will not affect the client's render distance. | 32 |  
| hit-players | Whether the projectile should run into players. | false |  
| hit-non-players | Whether the projectile should run into non-players. | true |  
| hit-ground | Whether the projectile should trigger the spell upon running into the ground. | true |  
| hit-air-at-end | Whether the projectile should trigger the spell if it reaches max-distance without hitting anything. | false |  
| hit-air-during | 	Whether the projectile should trigger the spell if it reaches max-distance without hitting anything. | false |  
| stop-on-hit-entity | Whether the projectile should stop upon hitting an entity. If this is false, it will continue through and could hit multiple targets. | true |  
| stop-on-hit-ground | Whether the projectile should stop upon hitting the ground. If this is false, it will pass through the ground and will not stop unless max-distance or max-duration is set | true |  
| spell | The spell to cast on hit. Must be a targeted spell that can hit the ground or an entity, depending on how the options above are set up. | explode |  


Example:
````yaml
test:
    spell-class: ".instant.ParticleProjectileSpell"
    projectile-velocity: 10
    tick-interval: 2
    spell-on-hit-air: spelltest
    spell-on-hit-entity: explode
````