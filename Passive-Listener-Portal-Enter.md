[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/PortalEnterListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `portalenter`

> [!WARNING]
> **Since 4.0 Beta 14.**


# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever an entity enters a portal created by the [`PortalSpell`](PortalSpell).
String-based [Spell Filter](Spell-Filter#legacy-string).



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional but may be a string-based [Spell Filter](Spell-Filter#legacy-string) filtering for the [`PortalSpell`](PortalSpell).
```yml
triggers:
    - portalenter (filter)
```



## Config Format Options:

(Unsupported for now.)
