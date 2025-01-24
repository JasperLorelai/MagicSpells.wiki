[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/HotbarDeselectListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `hotbardeselect`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player deselects an item on their hotbar.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional, but it may be a pipe-separated (`|`) list of items in the [[Magic Item String]] format.
```yml
triggers:
    - hotbardeselect (items)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
