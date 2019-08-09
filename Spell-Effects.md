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
For a spell effect to load successfully it needs to have at least a defined [`position`](#effect-positions-and-their-options) and [`effect`](#effect-types) with valid values.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spelleffects/SpellEffect.java)

### General Configuration:
|    **Option**    |                    **Description**                   |
|:----------------:|:----------------------------------------------------:|
|      `delay`     | Defines delay in ticks before the effect is played.  |
|     `chance`     | Defines chance of the effect playing.                |
|    `z-offset`    | Defines offset of the effect location on the Z axis. |
|  `height-offset` | Same as above, but for the Y axis.                   |
| `forward-offset` | Same as above, but for the X axis.                   |


### Effect Positions (and their options):
|                               **The configuration name**                              |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|:-------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|                                 `start` or `startcast`                                | Plays when the spell starts casting. This position does not wait for `cast-time` to finish.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|                        `pos1`, `position1`, `caster` or `actor`                       | Plays the effect at the caster's position on successful cast.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|                            `pos2`, `position2` or `target`                            | Plays the effect at the target's position or targeted location if either found.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|             `line` or `trail` ([Options](#line-position-specific-options))            | If a target or targeted location is present, this position plays the effect as a trail between the caster and the target (or targeted location) in that order.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `reverse_line`, `reverseline` or `rline` ([Options](#line-position-specific-options)) | A reverse version of the above.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|                                       `disabled`                                      | Plays when: a [Beam](https://github.com/TheComputerGeek2/MagicSpells/wiki/BeamSpell) or [BlockBeam](https://github.com/TheComputerGeek2/MagicSpells/wiki/BlockBeamSpell) spell hits a non transparent block, a Buff spell fades, the entity has an active [Haste spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Haste-Spell) and they stop sprinting, the entity dismounts from a [Steed spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Steed-Spell), a [Totem spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/TotemSpell) ends (at it's location), etc.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|                                       `delayed`                                       | Plays when a spell ends at the location - when projectiles land or hit something, when pulsers or totem spells end, etc.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|                                       `special`                                       | Plays the effect instantly at the center of an [AreaEffect spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/AreaEffectSpell).<br> It can also play at the location of these spells: *[Beam](https://github.com/TheComputerGeek2/MagicSpells/wiki/BeamSpell), [BlockBeam](https://github.com/TheComputerGeek2/MagicSpells/wiki/BlockBeamSpell), [Bomb](https://github.com/TheComputerGeek2/MagicSpells/wiki/BombSpell), [HomingMissile](https://github.com/TheComputerGeek2/MagicSpells/wiki/HomingMissileSpell), [HomingProjectile](https://github.com/TheComputerGeek2/MagicSpells/wiki/HomingProjectileSpell), [ItemProjectile](https://github.com/TheComputerGeek2/MagicSpells/wiki/ItemProjectileSpell), [Orbit](https://github.com/TheComputerGeek2/MagicSpells/wiki/OrbitSpell), [ParticleProjectile](https://github.com/TheComputerGeek2/MagicSpells/wiki/Particle-Projectile-Spell), [Projectile](https://github.com/TheComputerGeek2/MagicSpells/wiki/Projectile-Spell)* - on the interval defined by the specific spell option on these spells, until they land or hit something.<br> Or it can play at the location of entities created by the types of conjure spells until they are picked up or despawned. The interval is also specified by their specific spell options. |
|             `buff` or `active`([Options](#buff-position-specific-options))            | Plays the effect at the affected entity until the buff ends.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|                 `orbit` ([Options](#orbit-position-specific-options))                 | Plays the effect at orbit's location until the buff ends.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

#### Line position-specific options:
|     **Options**    |                                                      **Description**                                                     | **Default Value**                  |
|:------------------:|:------------------------------------------------------------------------------------------------------------------------:|------------------------------------|
| `max-distance`     | If the distance between the two points is greater than the max distance defined by this option the effect will not play. | 100 (Blocks)                       |
| `distance-between` | Defines the distance before the next effect should be played - until the second point is reached.                        | 1.0 (Block distance, double value) |

#### Buff position-specific options:
|    **Options**    |                                                                   **Description**                                                                  | **Default Value** |
|:-----------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------:|
| `effect-interval` | The interval in ticks for the effect - the dalay to wait before playing it again until the buff ends.                                              |         20        |
|    `modifiers`    | Conditions for this spell effect to play. (It's in the buff and orbit effect position because it only supports runnable effects - these positions) |        null       |

#### Orbit position-specific options:
|           **Options**          |                                                          **Description**                                                          |   **Default Value**  |
|:------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------:|:--------------------:|
|         `orbit-radius`         | The starting radius of the orbit.                                                                                                 | 1.0 (Block distance) |
|        `orbit-y-offset`        | Teh starting height offset.                                                                                                       | 0.0 (Block distance) |
|      `orbit-horiz-offset`      | The starting horizontal offset.                                                                                                   | 0.0 (Block distance) |
|   `orbit-horiz-expand-radius`  | The horizontal radius to expand on interval defined by ` orbit-horiz-expand-delay`.                                               | 0.0 (Block distance) |
|   `orbit-horiz-expand-delay`   | The interval in ticks at which to expand the horizontal radius of the orbit - distance is defined by `orbit-horiz-expand-radius`. |        0 ticks       |
|   `orbit-vert-expand-radius`   | The vertical radius to expand on interval defined by `orbit-vert-expand-delay`.                                                   | 0.0 (Block distance) |
|    `orbit-vert-expand-delay`   | The interval in ticks at which to expand the vertical radius of the orbit - distance is defined by `orbit-vert-expand-radius`.    |        0 ticks       |
| `orbit-seconds-per-revolution` | Duration of one full cycle of the orbit defined in seconds.                                                                       |         3.0s         |
|      `orbit-tick-interval`     | The interval in ticks for the orbit effect task.                                                                                  |        0 ticks       |


### Effect Types:
The effect types that have a hyperlink include special options that are specific to that effect. Click on the hyperlink to see the configuration of these options.

**Types:**
* [`actionbartext`](#action-bar-text)
* [`bossbar`](#boss-bar)
* [`broadcast`](#broadcast)
* `cloud` - has `radius` in block distance, 3 by default.
* `dragondeath`
* `ender`
* `explosion`
* `fireworks` **(not documented yet)**
* `itemcooldown` **(not documented yet)**
* `itemspray` **(not documented yet)**
* `lightning`
* `nova` **(not documented yet)**
* `particles` **(not documented yet)**
* `particlespersonal` **(not documented yet)**
* `particlecloud` **(not documented yet)**
* `potion` **(not documented yet)**
* `smokeswirl` **(not documented yet)**
* `smoketrail` **(not documented yet)**
* `sound` **(not documented yet)**
* `soundpersonal` **(not documented yet)**
* `spawn`
* `splash` **(not documented yet)**
* `title` **(not documented yet)**
* `effectlib` **(not documented yet)**
* `effectlibline` **(not documented yet)**
* `effectlibentity` **(not documented yet)**





---
### Action Bar Text:
**Description:** Shows a message on your action bar.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spelleffects/ActionBarTextEffect.java)

**Configuration:**

|  **Option** |                        **Description**                        | **Default Value** |
|:-----------:|:-------------------------------------------------------------:|:-----------------:|
|  `message`  | Text to display. Supports color codes.                        |        null       |
| `broadcast` | Defines if this message should be broadcasted to all players. |       false       |

**Example:**
```yaml
actionbar:
    spell-class: ".instant.DummySpell"
    effects:
        eff1:
            position: caster
            effect: actionbartext
            message: "&6&lThis is a test message!"
            broadcast: false
```
[Back to Effect Types](#effect-types)



---
### Boss Bar:
**Description:** Shows a message on the boss bar.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spelleffects/BossBarEffect.java)

**Configuration:**

|  **Option** |                                                  **Description**                                                 | **Default Value** |
|:-----------:|:----------------------------------------------------------------------------------------------------------------:|:-----------------:|
|   `title`   | Title of the boss bar.                                                                                           |         ""        |
|   `color`   | Case insensitive. Valid colors: `Pink`, `blue`, `red`, `green`, `yellow`, `purple` and `white`.                  |        red        |
|   `style`   | Case insensitive. Valid style values: `Solid`, `segmented_6`, `segmented_10`, `segmented_12` and `segmented_20`. |       solid       |
|  `variable` | Name of the variable to display on the boss bar.                                                                 |         ""        |
| `max-value` | Max value for the variable.                                                                                      |        100        |
|  `duration` | Duration of the boss bar.                                                                                        |         60        |
|  `progress` | Progress of the boss bar.                                                                                        |         1         |
| `broadcast` | Defines if this bossbar should be broadcasted to all players.                                                    |       false       |

**Example:**
```yaml
bossbar:
    spell-class: ".instant.DummySpell"
    effects:
        eff1:
            position: caster
            effect: bossbar
            title: "&bTest Boss Bar Message!"
            color: RED
            style: SOLID
            progress: 0.75
            duration: 100

variables:
    boss_bar:
        type: player
        default: 1
        min: 1
        max: 100

bossbarvariable:
    spell-class: ".instant.DummySpell"
    str-cast-self: "%var:boss_bar%"
    effects:
        eff1:
            position: caster
            effect: bossbar
            title: "&eBoss Bar Variable:"
            color: GREEN
            style: SEGMENTED_20
            variable: boss_bar
            max-value: 100
            duration: 100
```
[Back to Effect Types](#effect-types)



---
### Broadcast:
**Description:** Broadcasts a message

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spelleffects/BroadcastEffect.java)

**Configuration:**

| **Option** |                                                         **Description**                                                         | **Default Value** |
|:----------:|:-------------------------------------------------------------------------------------------------------------------------------:|:-----------------:|
|  `message` | Text to be sent. Supports color codes and these placeholders: `%a` - caster's name, `%t` - target's name, `%n` - entity's name. |         ""        |
|   `range`  | Range of the broadcast. (0 is global)                                                                                           |         0         |
| `targeted` | Defines whether the message should be broadcasted to the target instead.                                                        |       false       |

**Example:**
```yaml
broadcast:
    spell-class: ".instant.DummySpell"
    effects:
        eff1:
            position: caster
            effect: broadcast
            message: "&bTest Broadcast!"
            range: 25
```
[Back to Effect Types](#effect-types)