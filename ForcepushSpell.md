Instant spell. Pushes away nearby entities from the caster.

**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| range | range of the push | 3 |
| pushback-force | force of the push  | 30 |
| additional-vertical-force | additional vertical force of the push | 15 |
| max-vertical-force | max vertical force of the push | 20 |

**Example:**
```yaml
forcepush:
    spell-class: ".instant.ForcepushSpell"
    name: forcepush
    cast-item: stick
    cooldown: 20
    range: 8
    pushback-force: 20
    additional-vertical-force: 20
    max-vertical-force: 20
    description: Pushes away nearby enemies.
    cost:
        - mana 75
        - redstone 5
    str-cost: 75 mana, 5 redstone dust.
    str-cast-self: You push everyone away!
```