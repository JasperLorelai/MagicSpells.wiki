[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/InsideBlockListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `insideblock`

> [!WARNING]
> **Since 4.0 Beta 14.** 


# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `true` |



# Description:

The listener activates whenever an entity enters a block as specified [here](https://jasperlorelai.eu/paperdocs/-/io/papermc/paper/event/entity/EntityInsideBlockEvent.html).



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional but may be a comma-separated list of [Block Data](Other-Data-Types#block-data).
```yml
triggers:
    - insideblock (blocks)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
