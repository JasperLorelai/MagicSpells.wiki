# Explode Effect

[Source Code](https://github.com/Chronoken/EffectLib/blob/master/src/main/java/de/slikey/effectlib/effect/ExplodeEffect.java)

**Description:** This effect creates a large explosion.

## Configuration:
| Option | Description | Type | Default Value |
|---|---|---|---|
| `particle1` | The name of the first particle that is displayed in the explosion. (uses different particle names compared to general magicspells). The list of these particles can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). | String | `EXPLOSION_NORMAL` |
| `particle2` | The name of the second particle that is displayed in the explosion. (uses different particle names compared to general magicspells). The list of these particles can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html). | String | `EXPLOSION_HUGE` |
| `amount` | The number of smoke-sparks spawned by the explosion. | Integer | `25` |
| `sound` | The sound effect played by the explosion. This can be either be a vanilla sound or a custom sound from a resource pack. | Sound | `ENTITY_GENERIC_EXPLOSION` |
| `type` | The type of effect used. The three types are `DELAYED`, `INSTANT`, and `REPEATING`. | String | `INSTANT` |
| `speed` | The speed of the explosion particles.| Float | `0.5` |

### Example:
```yaml
ExplodeExample:
    spell-class: ".instant.DummySpell"
    effects:
      Effect1:
        position: caster
        effect: effectlib 
        effectlib:
            class: ExplodeEffect
            particle1: EXPLOSION_NORMAL
            particle2: EXPLOSION_HUGE
            amount: 25
            sound: ENTITY_GENERIC_EXPLOSION
            type: INSTANT
            speed: 0.5
```