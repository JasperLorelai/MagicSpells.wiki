# Leap Spell
##### Instant spell. A spell that propels the caster in a certain direction depending on the options set.

**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| rotation | Changes the direction of forward-velocity in degrees right 90 left -90 back 180. | 0 |
| upward-velocity | The power at which the player is launched upward. You need at least some height to properly move forward. | 15 |
| forward-velocity | The power at which the player is launched. Negative numbers will send you backward. | 40 |
| client-only | Whether to use packets or not. | false |
| cancel-damage | Whether or not the player should ignore the next instance of fall damage when using this spell. | true |
| add-velocity-instead | Whether the velocity should be added instead of set. | false |
| land-spell | Spell to cast when landing (Only works if you take fall damage). | "" |

**Example:**
````yaml
leap:
  spell-class: ".instant.LeapSpell"
  name: leap
  cooldown: 6
  cast-item: stick
  cost:
    - mana 10
    - feather 1
  str-cost: "10 mana, 1 feather"
  forward-velocity: 40
  upward-velocity: 15
  cancel-damage: true
````