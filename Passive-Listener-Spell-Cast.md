[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/SpellCastListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `spellcast`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity has started casting a spell.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional but can be a string-based [Spell Filter](Spell-Filter#legacy-string).
```yml
triggers:
    - spellcast (filter)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
