# Cone Effect

[Source Code](https://github.com/Chronoken/EffectLib/blob/master/src/main/java/de/slikey/effectlib/effect/ConeEffect.java)

**Description:** This effect creates a swirly cone extending out from the source location.

## Configuration:
| Option | Description | Type | Default Value |
|---|---|---|---|
| `particle` | The name of the particle that is displayed. (uses different particle names compared to general magicspells). The list of these particles can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). | String | `FLAME` |
| `particles` | The number of cone-particles that are displayed. | Integer | `10` |
| `lengthGrow` | Growing per iteration in the length. | Float | `0.05` |
| `angularVelocity` | Turns the effect by this angle each iteration around the y-axis. | Double | `0.19635` |
| `radiusGrow` | Growth in blocks per iteration on the radius. | Float | `0.006` |
| `particlesCone` | Conesize in particles per cone. | Integer | `180` |
| `rotation` | Start-angle or rotation of the cone. | Double | `0` |
| `randomize` | Whether the rotation and angle of the cone should be random on creation. | Boolean | `false` |
| `type` | The type of effect used. The three types are `DELAYED`, `INSTANT`, and `REPEATING`. | String | `REPEATING` |
| `period` | How long to wait, in ticks, between each iteration. | Integer | `1` |
| `iterations` | Number of times to repeat the effect. | Integer | `200` |

### Example:
```yaml
ConeExample:
    spell-class: ".instant.DummySpell"
    effects:
      Effect1:
        position: caster
        effect: effectlib 
        effectlib:
            class: CircleEffect
            particle: FLAME
            particles: 10
            lengthGrow: 0.05
            radiusGrow: 0.006
            particlesCone: 180
            rotation: 0
            randomize: false
            type: REPEATING
            period: 1
            iterations: 200
```