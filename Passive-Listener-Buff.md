[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/BuffListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `buff`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `false` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener ensures the buff spells specified in `spells` are always active. **Since 4.0 Beta 13** non-buff spells listed are also cast on enable.
* Enables spells on:
  - MagicSpells reloads.
  - Entity caster spawns.
  - Chunk where the entity caster is loaded.
  - GameMode is switched to `survival` or `adventure`.
  - Player joins.
  - Player respawns.
  - Player learns this passive spell.
* Disables buffs on:
  - Chunk where entity caster is unloaded.
  - GameMode of the player caster is switched to `creative` or `spectator`.
  - Player leaves.
  - Player dies.
  - Caster is forced to forget this passive spell.



## [String Format](PassiveSpell#string-format-trigger) Options:

```yml
triggers:
    - buff
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

(Unsupported for now.)
