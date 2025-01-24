[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/TakeDamageListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `takedamage`

> [!WARNING]
> Since **4.0 Beta 17** this trigger [has been deprecated](Deprecations#passivespell-passive-triggers-take-damage).



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity takes damage from another entity.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional but may be a pipe-separated (`|`) list of [DamageCause](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) or items following the [[Magic Item String]] format.
```yml
triggers:
    - takedamage (causes or items)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
