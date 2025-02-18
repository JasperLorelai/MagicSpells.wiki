[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/EquipListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `equip`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `false` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player equips their armor. **Since 4.0 beta 17** the trigger activates for non-players as well.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional, but it may be a pipe-separated (`|`) list of items in the [[Magic Item String]] format.
```yml
triggers:
    - equip (items)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
