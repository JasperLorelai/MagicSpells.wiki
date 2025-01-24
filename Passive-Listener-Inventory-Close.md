[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/InventoryCloseListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `inventoryclose`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `false` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player closes an inventory.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional but may be a comma-separated list of inventory names.
```yml
triggers:
    - inventoryclose (inventory names)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
