[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/PlayerMoveListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `playermove`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player moves.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional but may be a tolerance value that dictates how long the distance of the movement should be to activate the passive trigger.
```yml
triggers:
    - playermove (tolerance)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
