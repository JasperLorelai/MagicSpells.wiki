[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/PickupItemListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `pickupitem`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player picks up an item.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional but may be a pipe-separated (`|`) list of items following the [[Magic Item String]] format.
```yml
triggers:
    - pickupitem (items)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
