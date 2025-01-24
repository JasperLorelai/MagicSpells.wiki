[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/RightClickBlockCoordListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `rightclickblockcoord`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `true` |



# Description:

The listener activates whenever a player right-clicks a block at a specified location.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument must be a semi-colon-separated list of locations to listen to, with the format  `worldname,x,y,z`.
```yml
triggers:
    - rightclickblockcoord (locations)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
