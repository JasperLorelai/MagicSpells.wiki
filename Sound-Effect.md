**Description:** Plays a Minecraft sound.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spelleffects/SoundEffect.java)

### Configuration:
| **Option** | **Description** | **Default Value** |
| ---------- | --------------- | ----------------- |
| `sound` | Sound name. | random.pop |
| `volume` | The volume of the sound | 1.0F |
| `pitch` | The pitch of the sound | 1.0F |

Sound names can be found at https://goo.gl/QaqiyF

### Example:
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