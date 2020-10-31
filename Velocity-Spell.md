# Velocity Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/instant/VelocitySpell.java)

**Description:** Instant spell. A spell that sets your velocity upon the direction you are looking at.
Spell power affects this spell.

### Configuration:
| **Option**             | **Description**                                          | **Variable Type** | **Default Value** |
|------------------------|----------------------------------------------------------|-------------------|-------------------|
| `speed`                | The speed of the Velocity.                               | Float             | `40`              |
| `cancel-damage`        | Defines if the velocity change should cause fall damage. | Boolean           | `true`            |
| `add-velocity-instead` | Whether the velocity should be added instead of set.     | Boolean           | `false`           |

### Example:
```yaml
velocity:
  spell-class: ".instant.VelocitySpell"
  speed: 40
  cancel-damage: false
```