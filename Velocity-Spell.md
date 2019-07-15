# Velocity Spell
##### Instant spell. A spell that sets your velocity upon the direction you are looking at.
Spell power affects this spell.

**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| speed | The speed of the Velocity. | 40 |
| add-velocity-instead | Whether the velocity should be added instead of set. | false |

**Example:**
````yaml
velocity:
  spell-class: ".instant.VelocitySpell"
  speed: 40
````