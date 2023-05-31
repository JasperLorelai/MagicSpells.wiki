# Trace Effect

[Source Code](https://github.com/Chronoken/EffectLib/blob/master/src/main/java/de/slikey/effectlib/effect/TraceEffect.java)

**Description:** This effect creates a trail of particles behind the target entity.

## Configuration:
| Option | Description | Type | Default Value |
|---|---|---|---|
| `particle` | The name of the particle that is displayed. (uses different particle names compared to general magicspells). The list of these particles can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). | String | `FLAME` |
| `refresh` | The number of iterations to wait before refreshing particles. | Integer | `5` |
| `maxWayPoints` | The maximum number of way points created by the effect. | Integer | `30` |
| `type` | The type of effect used. The three types are `DELAYED`, `INSTANT`, and `REPEATING`. | String | `REPEATING` |
| `period` | How long to wait, in ticks, between each iteration. | Integer | `1` |
| `iterations` | Number of times to repeat the effect. | Integer | `600` |

### Example:
```yaml
TraceExample:
    spell-class: ".instant.DummySpell"
    effects:
      Effect1:
        position: caster
        effect: effectlib 
        effectlib:
            class: TraceEffect
            particle: FLAME
            refresh: 5
            maxWayPoints: 30
            type: REPEATING
            period: 1
            iterations: 600
```