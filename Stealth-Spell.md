# Stealth Spell
#### Buff spell that makes you unable to be targeted by mobs.
This buff spell has no individual options.

Example:
````yaml
stealth:
    spell-class: ".buff.StealthSpell"
    name: stealth
    description: Become invisible to monsters.
    cast-item: bone
    cooldown: 60
    duration: 20
    cost:
        - mana 15
    str-cost: 15 mana
    str-cast-self: You become invisble to monsters.
    str-fade: You are no longer invisible to monsters.
````