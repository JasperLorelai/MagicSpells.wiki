[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/TeleportListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `teleport`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player teleports.



## [String Format](PassiveSpell#string-format-trigger) Options:

Arguments are optional but may be a comma-separated list of [teleport causes](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/player/PlayerTeleportEvent.TeleportCause.html).
```yml
triggers:
    - teleport (causes)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
