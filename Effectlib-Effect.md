**Description:** Allows you to use effectlib effects in your spells (Effectlib is an external plugin that allows you to create things like particle spheres easily)

**Plugin Source:** https://github.com/Chronoken/EffectLib

### Configuration:
| Option | Description | Default Value |
|---|---|---|
| `effectlib` | Starts a section where you define the effect-specific options. | `null` |
| `class` | Defines the effectlib class. A list of these classes can be found [[here\|List-of-Effectlib-Classes]]. | `""` |
| `particle` | The name of the particle that is displayed. Use Spigot particle names which can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). | `spell_mob` |
| `particles` | The number of particles that are displayed. | `50` |
| `color` | The HEX color of the particle. `REDSTONE`, `SPELL_MOB` and `SPELL_MOB_AMBIENT` particles can be colored. | `000000` |
| `relativeOffset` | The x,y,z offset relative to the caster, will follow where you look. | `0,0,0` |
| `iterations` | How many times the effect is played. | `500` |
| `period` | How many ticks in between each iteration. | `1` |
| `material` | Defines the block type to be used in `BLOCK_CRACK`, `BLOCK_DUST` and `FALLING_DUST`. | `""` |
| `materialData` | The data value of the material being used. | `0` |
| `speed` | The speed of the particle. | `0` |
| `delay` | A delay before the effect is played (in ticks). | `0` |
| `visibleRange` | Display particles to players within this radius. | `32` |
| `offset` | The x,y,z offset relative to the caster, will not follow where you look. | `0,0,0` |
| `targetOffset` | Will offset the target location. | `0,0,0` |
| `yaw`, `yawOffset` | Used to modify the direction of the origin location. | `0` |
| `pitch`, `pitchOffset` | Used to modify the direction of the origin location. | `0` |
| `particleOffsetX` | This can be used to apply x offset to spawned particles. | `0` |
| `particleOffsetY` | This can be used to apply y offset to spawned particles. | `0` |
| `particleOffsetZ` | This can be used to apply z offset to spawned particles. | `0` |
| `particleSize` | Used to scale up or down the size of particles. | `1` |
| `disappearWithOriginEntity` | Should this effect stop playing if the origin entity becomes invalid? | `false` |
| `disappearWithTargetEntity` | Should this effect stop playing if the target entity becomes invalid? | `false` |
| `type`| The type of effect used (not to be confused with the `class` option). The three types of effects are `DELAYED`, `INSTANT`, and `REPEATING`. `DELAYED` effects are delayed once based on the interval of time specified in the `delay` option. `INSTANT` effects are played once instantly. `REPEATING` effects are played instantly several times based on the interval of time specified in the `period` option and the number of times specified in the `iterations` option.| `Varies`|

A list of classes and their specific options can be found at http://reference.elmakers.com/#effectlib.

### Example:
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