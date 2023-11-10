[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/CreatureTargetSpell.java)

```yml
spell-class: ".targeted.CreatureTargetSpell"
```



# Description

If the caster is a mob it will cast a [`spell`](Spell-chaining#sub-spells) on the mob's current target.


# Example:

```yml
mythicmob-ability1:
    spell-class: ".targeted.CreatureTargetSpell"
    spell: combust

combust:
    spell-class: ".targeted.CombustSpell"
    range: 20
    fire-ticks: 100
    fire-tick-damage: 1
    prevent-immunity: true
    target-players: true
```
