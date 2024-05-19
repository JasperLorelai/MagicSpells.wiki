[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/SoundEffect.java)

```yml
effect: sound
```



# Description:

Plays a Minecraft sound. You can use [the Soundboard resource](https://jasperlorelai.eu/soundboard) to assist you in setting up this effect.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `sound` | Sound name. Can be a resource pack's sound name. | String | `entity.llama.spit` |
| `volume` | The volume of the sound. | Float | `1` |
| `pitch` | The pitch of the sound. (0-2) | Float | `1` |
| `category` | Define a [sound category](https://jasperlorelai.eu/paperdocs/org/bukkit/SoundCategory.html#enum-constant-summary). | String | `"master"` |



# Example:

```yml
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
