[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/ManaChangeListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `manachange`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player's mana changes.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional but may be a comma-separated list of [mana change reasons](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/mana/ManaChangeReason.java).
```yml
triggers:
    - manachange (reasons)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
