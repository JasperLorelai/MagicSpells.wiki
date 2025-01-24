[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/ResourcePackListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `resourcepack`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `false` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player's resource pack status changes.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional but may a comma-separated list of [resource pack statuses](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/player/PlayerResourcePackStatusEvent.Status.html).
```yml
triggers:
    - resourcepack (statuses)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
