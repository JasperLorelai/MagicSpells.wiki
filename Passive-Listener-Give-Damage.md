[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/GiveDamageListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `givedamage`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity deals damage to another entity.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional, but it may be a pipe-separated (`|`) list of items in the [[Magic Item String]] format or [damage causes](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html).
```yml
triggers:
    - givedamage (items or damage causes)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
