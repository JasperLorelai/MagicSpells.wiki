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
* [`particles`](#particles)
* [`actionbartext`](#action-bar-text)
* [`bossbar`](#boss-bar)
* [`broadcast`](#broadcast)
* [`nova`](#nova)
* [`sound`](#sound)
* [`title`](#title)
* [`effectlib`](#effectlib)
* `cloud` - has `radius` in block distance, 3 by default.
* `dragondeath`
* `ender`
* `explosion`
* `fireworks` **(not documented yet)**
* `itemcooldown` **(not documented yet)**
* `itemspray` **(not documented yet)**
* `lightning`
* `particles` **(not documented yet)**
* `particlespersonal` **(not documented yet)**
* `particlecloud` **(not documented yet)**
* `potion` **(not documented yet)**
* `smokeswirl` **(not documented yet)**
* `smoketrail` **(not documented yet)**
* `soundpersonal` **(not documented yet)**
* `spawn`
* `splash` **(not documented yet)**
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



---
### Nova:
**Description:** Creates an expanding block nova

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spelleffects/NovaEffect.java)

**Configuration:**

| **Option** |                                                         **Description**                                                         | **Default Value** |
|:----------:|:-------------------------------------------------------------------------------------------------------------------------------:|:-----------------:|
|  `type` | Block type. |         51        |
|  `radius` | Radius of the nova. |         3        |
|   `circle-shape`  | If set to true, nova will form a circle, if set to false, a square.                                                                                          |         false         | 
| `expanding-radius-change` | How big should each wave be, in blocks.                                                       |       1       | 
|  `start-radius` | The starting radius of the nova. |         0        |
|  `height-per-tick` | Height per new wave. |         0        |
|  `expanding-radius-change` | How big should each wave be, in blocks. |         1        |
|  `expand-interval` | Interval between forming a new wave. |         5        |
|  `remove-previous-blocks` | Whether it should remove the previous wave of blocks. |         true        |


**Example:**
```yaml
nova:
    spell-class: ".instant.DummySpell"
    effects:
        eff1:
            position: caster
            effect: nova
            range: 1
            type: stone
            start-radius: 1
            expanding-radius-change: 1
            radius: 10
            circle-shape: true
            expand-interval: 4
```
[Back to Effect Types](#effect-types)



---
### Sound:
**Description:** Plays a minecraft sound.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spelleffects/SoundEffect.java)

**Configuration:**

| **Option** |                                                         **Description**                                                         | **Default Value** |
|:----------:|:-------------------------------------------------------------------------------------------------------------------------------:|:-----------------:|
|  `sound` | Sound name. |         random.pop        |
|  `volume` | The volume of the sound |         1.0F        |
|   `pitch`  | The pitch of the sound|         1.0F         | 

Sound names can be found at https://goo.gl/QaqiyF

**Example:**
```yaml
sound:
    spell-class: ".instant.DummySpell"
    effects:
      Sound:
        position: target
        effect: sound 
        sound: entity.zombie_villager.converted
        volume: 4
        pitch: 0.8
```
[Back to Effect Types](#effect-types)



---
### Title:
**Description:** Plays a title on your screen.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spelleffects/TitleEffect.java)

**Configuration:**

| **Option** |                                                         **Description**                                                         | **Default Value** |
|:----------:|:-------------------------------------------------------------------------------------------------------------------------------:|:-----------------:|
|  `fade-in` | Time it takes for the title to fade in. |         10        |
|  `stay` | Duration of the title. |         40        |
|   `fade-out`  | Time it takes for the title to fade out.|         10         |
|   `broadcast`  | Defines if this message should be broadcasted to all players. |         false        |  

**Example:**
```yaml
title1:
    spell-class: ".instant.DummySpell"
    effects:
        titleeffect:
          position: caster
          effect: title
          title:
          subtitle: "&4> &c&lYou have been killed. &4<"
          fade-in: 5
          stay: 40
          fade-out: 5
```
[Back to Effect Types](#effect-types)



---
### Particles:
**Description:** Plays a particle effect.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spelleffects/ParticlesEffect.java)

**Configuration:**

| **Option** |                                                         **Description**                                                         | **Default Value** |
|:----------:|:-------------------------------------------------------------------------------------------------------------------------------:|:-----------------:|
|  `particle-name` | the name of the particle that is displayed. |         ""        |
|  `horiz-spread` | Defines How much the particle is spread horizontally. |         0.2F        |
|   `vert-spread`  | Defines How much the particle is spread vertically. |         0.2F         |
|   `speed`  | The speed of the particle |         0.2F        |  
|   `count`  | The amount of particles that are displayed in the effect. |         5        |  
|   `y-offset`  | Offsets the start position along the Y axis |         1        |  

All particle names can be found at https://goo.gl/5mnajo.

**Example:**
```yaml
lavabuff:
    spell-class: ".buff.DummySpell"
    duration: 10
    effect-interval: 5
    effects:
          lava:
               position: caster
               effect: particles
               particle-name: lava
               horiz-spread: 0.3
               vert-spread: 0.3
               speed: 0.2
               count: 8
```
[Back to Effect Types](#effect-types)



---
### Effectlib:
**Description:** Allows you to use effectlib effects in your spells (Effectlib is an external plugin that allows you to create things like particle spheres easily)

**Effectlib plugin page:** https://dev.bukkit.org/projects/effectlib
**Plugin Source:** https://github.com/Slikey/EffectLib

**Configuration:**

| **Option** |                                                         **Description**                                                         | **Default Value** |
|:----------:|:-------------------------------------------------------------------------------------------------------------------------------:|:-----------------:|
|  `effectlib` |  Starts a section where you define the effect specific options |         null        |
|  `class` | Defines the effectlib class |         ""        |
|   `particle`  | the name of the particle that is displayed. (uses different particle names compared to general magicspells) |         spell_mob         |
|   `particles`  | the amount of particles that are displayed |         50         |
|   `color`  | The HEX color of the particle. `REDSTONE`, `SPELL_MOB` and `SPELL_MOB_AMBIENT` particles can be colored.   |         000000        |  
|   `relativeOffset`  | The x,y,z offset to the caster |         0,0,0        |  
|   `iterations`  | How many times the effect is played |         500        |  
|   `period`  | How many ticks in between each iteration |         1        |  
|   `material`  | Defines the block type to be used in `BLOCK_CRACK`, `BLOCK_DUST` and `FALLING_DUST` |         ""        |  
|   `materialData`  | The data value of the material being used |         0        |

All effectlib particle names with more information regarding them can be found at https://github.com/Slikey/EffectLib/blob/master/src/main/java/de/slikey/effectlib/util/ParticleEffect.java.

A list of classes and their specific options can be found at http://reference.elmakers.com/#effectlib.

**Example:**
```yaml
sphere:
    spell-class: ".instant.DummySpell"
    effects:
      Effect1:
        position: caster
        effect: effectlib 
        effectlib:
            class: SphereEffect
            particle: REDSTONE
            color: 2AB4DD
            radius: 1
            particles: 10
            period: 1
            iterations: 1
            relativeOffset: 0,1,0
            delay: 0
      Effect2:
        position: caster
        effect: effectlib 
        effectlib:
            class: SphereEffect
            particle: REDSTONE
            color: 2AB4DD
            radius: 1
            particles: 10
            period: 1
            iterations: 1
            relativeOffset: 0,2,0
            delay: 0
```
[Back to Effect Types](#effect-types)