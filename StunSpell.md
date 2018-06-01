# **StunSpell**

### Description:

Targeted Spell. Stuns the target.

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| duration | Duration of the stun| 10 |
----

### Spell Default:

````yaml
Stun: 
    spell-class: ".targeted.HealSpell"
    name: Stun
    cast-item: stick
    cooldown: 15
    duration: 6
    str-cast-target: "%a has stunned you"
````