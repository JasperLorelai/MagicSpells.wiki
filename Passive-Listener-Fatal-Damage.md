[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/FatalDamageListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `fataldamage`

> [!WARNING]
> Since **4.0 Beta 17** this trigger [has been deprecated](Deprecations#passivespell-passive-triggers-fatal-damage).



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity is dealt fatal damage.



## [String Format](PassiveSpell#string-format-trigger) Options:

**Since 4.0 Beta 13**, you can optionally list pipe-separated (`|`) [damage causes](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html).
```yml
triggers:
    - fataldamage (causes)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
