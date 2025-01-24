[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/FoodLevelChangeListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `foodlevelchange`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player's food level changes.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional, but it may be a pipe-separated (`|`) list of items using the [[Magic Item String]] format.
```yml
triggers:
    - foodlevelchange (items)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
