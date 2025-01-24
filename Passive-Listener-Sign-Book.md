[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/SignBookListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `signbook`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player edits a book.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional but may be a comma-separated list of pages. If specified, the trigger will only activate if the edited book contains the page specified.
```yml
triggers:
    - signbook (pages)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
