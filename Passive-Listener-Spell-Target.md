[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/SpellTargetListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `spelltarget`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity has targeted another entity with a spell.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional but may be a string-based [Spell Filter](Spell-Filter#legacy-string).
```yml
triggers:
    - spelltarget (filter)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
