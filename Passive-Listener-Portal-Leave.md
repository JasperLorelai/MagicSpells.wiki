[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/PortalLeaveListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `portaleave`

> [!WARNING]
> **Since 4.0 Beta 14.**


# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity exits a portal created by the [`PortalSpell`](PortalSpell).



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional but may be a string-based [Spell Filter](Spell-Filter#legacy-string) filtering for the [`PortalSpell`](PortalSpell).
```yml
triggers:
    - portaleave (filter)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
