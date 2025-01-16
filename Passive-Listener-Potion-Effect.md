[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/PotionEffectListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `potioneffect`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever the state of an entity's potion effect status changes.



## [String Format](PassiveSpell#string-format-trigger) Options:

Each option is a comma-separated list but can be replaced with a wildcard (`*`):
- `(type)` - List of [potion effect types](https://jasperlorelai.eu/paperdocs/org/bukkit/potion/PotionEffectType.html#field-summary).
- `(action)` - List of [actions](https://jasperlorelai.eu/paperdocs/org/bukkit/event/entity/EntityPotionEffectEvent.Action.html#enum-constant-summary) that caused the change in status of the potion effect.
- `(cause)` - The [cause](https://jasperlorelai.eu/paperdocs/org/bukkit/event/entity/EntityPotionEffectEvent.Cause.html#enum-constant-summary) of why the potion effect status changed.
```yml
triggers:
    - potioneffect (type) (action) (cause)
```



## Config Format Options:

(Unsupported for now.)
