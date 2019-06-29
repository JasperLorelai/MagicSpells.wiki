# StunSpell
**Description:** A targeted spell that stuns the target both from moving and looking around.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spells/targeted/StunSpell.java)

### Configuration Options:
|   Option   |                            Description                           | Variable Type | Default Value |
|:----------:|:----------------------------------------------------------------:|:-------------:|:-------------:|
| `duration` | Duration of the stun defined in server ticks.                    |    Integer    |      200      |
| `interval` | Sets the interval of applying the stun, defined in server ticks. |    Integer    |       5       |

### Example:
```yaml
Stun:
    spell-class: ".targeted.StunSpell"
    cast-item: stick
    duration: 120
    interval: 5
    str-cast-target: "%a has stunned you."
    str-cast-self: "You have stunned %t."
```