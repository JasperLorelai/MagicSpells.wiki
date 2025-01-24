[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/LeftClickBlockCoordListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `leftclickblockcoord`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `true` |



# Description:

The listener activates whenever a player left-clicks a block at a specified location.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument should be a semicolon-separated (`;`) list of locations, following the format: `worldname,x,y,z`.
```yml
triggers:
    - leftclickblockcoord (locations)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
