# Flame Effect

[Source Code](https://github.com/Chronoken/EffectLib/blob/master/src/main/java/de/slikey/effectlib/effect/FlameEffect.java)

**Description:** This effect creates a flame-like aura.

## Configuration:
| Option | Description | Type | Default Value |
|---|---|---|---|
| `particle` | The name of the particle that is displayed. (uses different particle names compared to general MagicSpells). The list of these particles can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). | String | `FLAME` |
| `particles` | The number of particles displayed in each row. | Integer | `10` |
| `type` | The type of effect used. The three types are `DELAYED`, `INSTANT`, and `REPEATING`. | String | `REPEATING` |
| `period` | How long to wait, in ticks, between each iteration. | Integer | `1` |
| `iterations` | Number of times to repeat the effect. | Integer | `600` |

### Example:
```yaml
FlameExample:
    spell-class: ".instant.DummySpell"
    effects:
      Effect1:
        position: caster
        effect: effectlib 
        effectlib:
            class: FlameEffect
            particle: FLAME
            particles: 10
            type: REPEATING
            period: 1
            iterations: 600
```