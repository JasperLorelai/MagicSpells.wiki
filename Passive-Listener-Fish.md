[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/FishListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `fish`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Target | Caught Living Entity, otherwise hook Location |



# Description:

The listener activates whenever a player is fishing.



## [String Format](PassiveSpell#string-format-trigger) Options:

The argument is optional, but it may be a comma-separated list of [fishing states](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/player/PlayerFishEvent.State.html) or [entity types](Registry#entity-type).
```yml
triggers:
    - fish (states or entity types)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
