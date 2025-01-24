[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/SmithListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `smith`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player puts an item in a smithing table slot.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional but can be `any` or a list of comma-separated items following the [[Magic Item String]] format.
```yml
triggers:
    - smith (firstItems) (secondItems) (resultItems)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
