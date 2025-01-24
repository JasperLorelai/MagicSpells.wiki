[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/InventoryOpenListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `inventoryopen`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player opens an inventory (excluding the player's inventory).



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional but may be a comma-separated list of inventory names.
```yml
triggers:
    - inventoryopen (inventory names)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
