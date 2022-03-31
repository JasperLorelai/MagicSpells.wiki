# Stealth Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/StealthSpell.java)

## Targeting:
This spell can be casted by/on all living entities.

## Desctiption:
Buff spell that makes the entity unable to be targeted by other entities. This is referring to aggressive entities, not spell targeting.

## Uses:
Buff spell **Uses** increment whenever the entity is targeted by an aggressive entity.

## Configuration:
This buff spell has no individual options.

## Example:
```yaml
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
```