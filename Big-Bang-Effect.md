# Big Bang Effect

[Source Code](https://github.com/Chronoken/EffectLib/blob/master/src/main/java/de/slikey/effectlib/effect/BigBangEffect.java)

**Description:** This effect creates a big explosion with loud sounds.

## Configuration:
| Option | Description | Type | Default Value |
|---|---|---|---|
| `fireworkType` | The type of firework shape used for the effect. The list of firework types can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/FireworkEffect.Type.html). | String | `BURST` |
| `color` | The primary color of the effect. Accepts hexadecimal values as well as specific color names that can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Color.html).  | Hex/String | `RED` |
| `color2` | The secondary color of the effect. Accepts hexadecimal values as well as specific color names that can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Color.html). | Hex/String | `ORANGE` |
| `color3` | The tertiary color of the effect. Accepts hexadecimal values as well as specific color names that can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Color.html). | Hex/String | `BLACK` |
| `fadeColor` | The fade color of the effect. Accepts hexadecimal values as well as specific color names that can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Color.html). | Hex/String | `BLACK` |
| `intensity` | This value determines how many individual effects are added to the firework. | Integer | `2` |
| `radius` | The radius of the explosions created by this effect in blocks. | Float | `2` |
| `explosions` | The number of explosions created per iteration of this effect. | Integer | `10` |
| `soundInterval` | The interval between the sound that is played. | Integer | `5` |
| `sound` | The sound played by this effect. The list of sounds can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) | String | `ENTITY_GENERIC_EXPLODE` |
| `soundVolume` | The volume of the sound this effect plays. | Float | `100` |
| `soundPitch` | The pitch of a sound effect. Values greater than 1 will increase pitch, values less than 1 will lower pitch. | Float | `1` |
| `type` | The type of effect used. The three types are `DELAYED`, `INSTANT`, and `REPEATING`. | String | `REPEATING` |
| `period` | How long to wait, in ticks, between each iteration. | Integer | `2` |
| `iterations` | Number of times to repeat the effect. | Integer | `400` |

### Example:
```yaml
BigBangExample:
    spell-class: ".instant.DummySpell"
    effects:
      Effect1:
        position: caster
        effect: effectlib 
        effectlib:
            class: BigBangEffect
            fireworkType: BURST
            color: RED
            color2: ORANGE
            color3: BLACK
            fadeColor: BLACK
            intensity: 2
            radius: 2
            explosions: 10
            soundInterval: 5
            sound: ENTITY_GENERIC_EXPLODE
            soundVolume: 100
            soundPitch: 1
            type: REPEATING
            period: 2
            iterations: 400
```