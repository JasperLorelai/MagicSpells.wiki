# **HealSpell**

### Description:

Targeted Spell. A spell that heals the target.

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| cancel-if-full | Stop healing after full health | true |
| str-max-health | Message at max health | %t is already at max health. |
| heal-amount | Determines the amount of healing the target obtains | 10 |
----

### Spell Default:

````yaml
Heal: 
    spell-class: ".targeted.HealSpell"
    name: Heal
    cast-item: stick
    heal-amount: 5
    cancel-if-full: true
    can-target: players,wolf,cat
    obey-los: true
    cooldown: 9
    range: 12
    str-cast-self: You have healed %t.
    str-cast-target: "%a has healed you."
    str-no-target: No target to heal.
    str-max-health: "%t is already at max health."
````