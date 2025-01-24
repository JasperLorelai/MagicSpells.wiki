[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/JumpListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `jump`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity jumps. Cancelling the jump causes the entity to be teleported back to the location it jumped from. Teleport is not visible to players, but if a player triggers the event, it will be visible to the jumping player.



## [String Format](PassiveSpell#string-format-trigger) Options:

```yml
triggers:
    - jump
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
