# Spell Effects



## Description
Spell effects can be played at selected positions to make the effect play at start, during or after a spell is casted. For example you could make lightning strike you when you cast a particle projectile, you could make it cast at the position of the projectile all throughout its flight at a set interval, you could make it strike where the projectile lands, etc.

You can define spell effects in the spell option `effects`. This is not where the effect options go, but the effect name section which includes all of the effect options.

```yml
spell:
    spell-class: ".targeted.DummySpell"
    effects: # <-- Here
      1:
        position: target
        effect: lightning
      2:
        position: caster
        effect: particles
        particle-name: end_rod
        horiz-spread: .5
        vert-spread: .5
        speed: .1
        count: 10
```

The map keys `1` and `2` are the names of effects. The name of the effect does not matter. You could use them to describe the effect - you could rename `2` to `Particles` if you want. It's just important you don't have two same map keys in a map.



## Configuration
For a spell effect to load successfully it needs to have at least a defined [`position`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Effects/#effect-positions-and-their-options) and [`effect`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Effects/#effect-types-and-their-options) with valid values.


### General Configuration:
|    **Option**    |                    **Description**                   |
|:----------------:|:----------------------------------------------------:|
|      `delay`     | Defines delay in ticks before the effect is played.  |
|     `chance`     | Defines chance of the effect playing.                |
|    `z-offset`    | Defines offset of the effect location on the Z axis. |
|  `height-offset` | Same as above, but for the Y axis.                   |
| `forward-offset` | Same as above, but for the X axis.                   |


### Effect Positions (and their options):
|                                                                **The configuration name**                                                                |                                                                                                                                                                                                                                                                **Description**                                                                                                                                                                                                                                                                |
|:--------------------------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| `start` or `startcast`                                                                                                                                   | Plays when the spell starts casting. This position does not wait for `cast-time` to finish.                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `pos1`, `position1`, `caster` or `actor`                                                                                                                 | Plays the effect at the caster's position on successful cast.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `pos2`, `position2` or `target`                                                                                                                          | Plays the effect at the target's position or targeted location if either found.                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `line` or `trail` ([Options](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Effects/#line-position-specific-options))                        | If a target or targeted location is present, this position plays the effect as a trail between the caster and the target (or targeted location) in that order.                                                                                                                                                                                                                                                                                                                                                                                |
| `reverse_line`, `reverseline` or `rline` ([Options](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Effects/#line-position-specific-options)) | A reverse version of the above.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `disabled`                                                                                                                                               | Plays when: a Beam or BlockBeam spell hits a non transparent block, a Buff spell fades, the entity has an active Haste spell and they stop sprinting, the entity dismounts from a Steed spell, a Totem spell ends (at it's location), etc.                                                                                                                                                                                                                                                                                                    |
| `delayed`                                                                                                                                                | Plays when a spell ends at the location - when projectiles land or hit something, when pulsers or totem spells end, etc.                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `special`                                                                                                                                                | Plays the effect instantly at the center of an AreaEffect spell.<br> It can also play at the location of these spells: *Beam, BlockBeam, Bomb, HomingMissile, HomingProjectile, ItemProjectile, Orbit, ParticleProjectile, Projectile* - on the interval defined by the specific spell option on these spells, until they land or hit something.<br> Or it can play at the location of entities created by the types of conjure spells until they are picked up or despawned. The interval is also specified by their specific spell options. |
| `buff` or `active`([Options](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Effects/#buff-position-specific-options))                        | Plays the effect at the affected entity until the buff ends.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `orbit` ([Options](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Effects/#orbit-position-specific-options))                                 | Plays the effect at orbit's location until the buff ends.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

#### Line position-specific options:
|     **Options**    |                                                      **Description**                                                     | **Default Value**                  |
|:------------------:|:------------------------------------------------------------------------------------------------------------------------:|------------------------------------|
| `max-distance`     | If the distance between the two points is greater than the max distance defined by this option the effect will not play. | 100 (Blocks)                       |
| `distance-between` | Defines the distance before the next effect should be played - until the second point is reached.                        | 1.0 (Block distance, double value) |

#### Buff position-specific options:


#### Orbit position-specific options:

### Effect Types (and their options):










* [Action Bar Text](https://github.com/TheComputerGeek2/MagicSpells/wiki/ActionBarTextEffect)
* [Boss Bar](https://github.com/TheComputerGeek2/MagicSpells/wiki/BossBarEffect)
* [Broadcast](https://github.com/TheComputerGeek2/MagicSpells/wiki/BroadcastEffect)
* [Cloud](https://github.com/TheComputerGeek2/MagicSpells/wiki/CloudEffect)
* [Dragon Death](https://github.com/TheComputerGeek2/MagicSpells/wiki/DragonDeathEffect)
* [Effectlib](https://github.com/TheComputerGeek2/MagicSpells/wiki/EffectlibEffect)
* [Effectlib Entity](https://github.com/TheComputerGeek2/MagicSpells/wiki/EffectlibEntityEffect)
* [Effectlib Line](https://github.com/TheComputerGeek2/MagicSpells/wiki/EffectlibLineEffect)
* [Ender Signal](https://github.com/TheComputerGeek2/MagicSpells/wiki/EnderSignalEffect)
* [Explosion](https://github.com/TheComputerGeek2/MagicSpells/wiki/ExplosionEffect)
* [Fireworks](https://github.com/TheComputerGeek2/MagicSpells/wiki/FireworksEffect)
* [Item Cooldown](https://github.com/TheComputerGeek2/MagicSpells/wiki/ItemCooldownEffect)
* [Item Spray](https://github.com/TheComputerGeek2/MagicSpells/wiki/ItemSprayEffect)
* [Lightning](https://github.com/TheComputerGeek2/MagicSpells/wiki/LightningEffect)
* [Mob Spawner](https://github.com/TheComputerGeek2/MagicSpells/wiki/MobSpawnerEffect)
* [Nova](https://github.com/TheComputerGeek2/MagicSpells/wiki/NovaEffect)
* [Particle Cloud](https://github.com/TheComputerGeek2/MagicSpells/wiki/ParticleCloudEffect)
* [Particles](https://github.com/TheComputerGeek2/MagicSpells/wiki/ParticlesEffect)
* [Particles Personal](https://github.com/TheComputerGeek2/MagicSpells/wiki/ParticlesPersonalEffect)
* [Potion](https://github.com/TheComputerGeek2/MagicSpells/wiki/PotionEffect)
* [Smoke Swirl](https://github.com/TheComputerGeek2/MagicSpells/wiki/SmokeSwirlEffect)
* [Smoke Trail](https://github.com/TheComputerGeek2/MagicSpells/wiki/SmokeTrailEffect)
* [Sound](https://github.com/TheComputerGeek2/MagicSpells/wiki/SoundEffect)
* [Sound Personal](https://github.com/TheComputerGeek2/MagicSpells/wiki/SoundPersonalEffect)
* [Splash Potion](https://github.com/TheComputerGeek2/MagicSpells/wiki/SplashhPotionEffect)
* [Title](https://github.com/TheComputerGeek2/MagicSpells/wiki/TitleEffect)
