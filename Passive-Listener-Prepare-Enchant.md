[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/PrepareEnchantListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `prepareenchant`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player puts an item in an enchantment table slot.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional but may be a pipe-separated (`|`) list of items following the [[Magic Item String]] format.
```yml
triggers:
    - prepareenchant (items)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)