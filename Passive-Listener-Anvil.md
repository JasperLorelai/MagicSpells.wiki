[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/AnvilListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `anvil`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player puts an item in a slot of an anvil and attempts to repair it.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional. They can individually be `any` or items with the [[Magic Item String]] format separated by `|`.
```yml
triggers:
    - anvil (firstItems) (secondItems) (resultItems)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
