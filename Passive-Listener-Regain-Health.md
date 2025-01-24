[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/RegainHealthListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `regainhealth`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity regenerates health.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional but may be a comma-separated list of [health regain reasons](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/entity/EntityRegainHealthEvent.RegainReason.html).
```yml
triggers:
    - regainhealth (reasons)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
