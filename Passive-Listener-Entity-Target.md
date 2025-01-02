[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/EntityTargetListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `entitytarget`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity targets another entity.



## [String Format](PassiveSpell#string-format-trigger) Options:

Pipe separated list of .
The argument is optional, but it may be a pipe-separated (`|`) list of [target reasons](https://jasperlorelai.eu/paperdocs/org/bukkit/event/entity/EntityTargetEvent.TargetReason.html#enum-constant-summary).
```yml
triggers:
    - entitytarget (reasons)
```



## Config Format Options:

(Unsupported for now.)
