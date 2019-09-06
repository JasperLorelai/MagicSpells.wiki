An Instant Spell that heals yourself.

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| amount-healed | The amount of health to heal | 10 |
| str-at-full-health | Message that appears if the caster is already at full health | "You are already at full health." |

Example:
````yaml
prayer:
    spell-class: ".instant.PrayerSpell"
    name: prayer
    spell-icon: yellow_flower
    description: Heals yourself for five hearts.
    cast-item: stick
    cooldown: 15
    amount-healed: 10
    cost:
        - mana 10
    str-cost: 10 mana
    str-cast-self: You have healed yourself.
    str-at-full-health: You are already at full health.
````