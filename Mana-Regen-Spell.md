# Mana Regen Spell
#### Buff spell that increases your mana regen rate.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| regen-mod-amt | The amount of additional mana to receive each mana regen "tick". | 3 |


Example:
````yaml
ManaRegen:
    spell-class: ".buff.ManaRegenSpell"
    description: Increase mana regeneration for a time.
    cooldown: 300
    duration: 60
    regen-mod-amt: 3
    str-cast-self: Your thoughts race and flow with ease!
    str-fade: Your mind returns to normal.
````