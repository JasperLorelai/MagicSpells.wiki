# Particle Effect

[Source Code](https://github.com/Chronoken/EffectLib/blob/master/src/main/java/de/slikey/effectlib/effect/ParticleEffect.java)

**Description:** This effect plays a single particle that can be instant, repeating, or delayed based on the `type`.

## Configuration:
| Option | Description | Type | Default Value |
|---|---|---|---|
| `particle` | The name of the particle that is displayed. (uses different particle names compared to general magicspells). The list of these particles can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). | String | `FLAME` |
| `type` | The type of effect used. The three types are `DELAYED`, `INSTANT`, and `REPEATING`. | String | `REPEATING` |
| `period` | How long to wait, in ticks, between each iteration. | Integer | `1` |
| `iterations` | Number of times to repeat the effect. | Integer | `1` |

### Example:
```yaml
ParticleExample:
    spell-class: ".instant.DummySpell"
    effects:
      Effect1:
        position: caster
        effect: effectlib 
        effectlib:
            class: ParticleEffect
            particle: FLAME
            type: REPEATING
            period: 1
            iterations: 1
```