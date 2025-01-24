[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/InventoryActionListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `inventoryaction`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `open` action |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player opens or closes an inventory (excluding opening the player inventory).



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional but may be a comma-separated list of `open` or `close`. Only the opening action can be cancelled.
```yml
triggers:
    - inventoryaction (actions)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
