# **HealSpell**

Targeted Spell that heals the target.

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| heal-amount | Determines the amount of healing the target obtains. | 10 |
| check-plugins | Should the spell check heal related plugins? | true |
| cancel-if-full | Stop healing after full health. | true |
| str-max-health | Message at max health | %t is already at max health. | "%t is already at max health." |

### Spell Example:

````yaml
heal: 
    spell-class: ".targeted.HealSpell"
    name: heal
    range: 12
    cooldown: 9
    cast-item: stick
    can-target: players,wolf,cat
    heal-amount: 5
    cancel-if-full: true
    str-cast-self: "You have healed %t."
    str-cast-target: "%a has healed you."
    str-no-target: "No target to heal."
    str-max-health: "%t is already at max health."
````