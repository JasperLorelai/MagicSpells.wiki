**Description:** Allows you to use effectlib effects in your spells (Effectlib is an external plugin that allows you to create things like particle spheres easily)

**Effectlib plugin page:** https://dev.bukkit.org/projects/effectlib
**Plugin Source:** https://github.com/Slikey/EffectLib

### Configuration:
| **Option** | **Description** | **Default Value** |
| ---------- | --------------- | ----------------- |
| `effectlib` | Starts a section where you define the effect specific options | null |
| `class` | Defines the effectlib class | "" |
| `particle` | The name of the particle that is displayed. (uses different particle names compared to general magicspells) | spell_mob |
| `particles` | The number of particles that are displayed | 50 |
| `color` | The HEX color of the particle. `REDSTONE`, `SPELL_MOB` and `SPELL_MOB_AMBIENT` particles can be colored. | 000000 |
| `relativeOffset` | The x,y,z offset relative to the caster, will follow where you look | 0,0,0 |
| `iterations` | How many times the effect is played | 500 |
| `period` | How many ticks in between each iteration | 1 |
| `material` | Defines the block type to be used in `BLOCK_CRACK`, `BLOCK_DUST` and `FALLING_DUST` | "" |
| `materialData` | The data value of the material being used | 0 |
| `speed` | The speed of the particle | 0 |
| `delay` | a delay before the effect is played (in ticks) | 0 |
| `visibleRange` | display particles to players within this radius | 32 |
| `offset` | The x,y,z offset relative to the caster, will not follow where you look | 0,0,0 |
| `targetOffset` | will offset the target location | 0,0,0 |
| `yaw`, `yawOffset` | Used to modify the direction of the origin location | 0 |
| `pitch`, `pitchOffset` | Used to modify the direction of the origin location | 0 |
| `particleOffsetX` | This can be used to apply x offset to spawned particles | 0 |
| `particleOffsetY` | This can be used to apply y offset to spawned particles | 0 |
| `particleOffsetZ` | This can be used to apply z offset to spawned particles | 0 |
| `particleSize` | Used to scale up or down the size of particles, currently only works with the redstone particle in 1.13+ | 1 |
| `disappearWithOriginEntity` | Should this effect stop playing if the origin entity becomes invalid? | false |
| `disappearWithTargetEntity` | Should this effect stop playing if the target entity becomes invalid? | false |

All effectlib particle names with more information regarding them can be found at https://github.com/Slikey/EffectLib/blob/master/src/main/java/de/slikey/effectlib/util/ParticleEffect.java.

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