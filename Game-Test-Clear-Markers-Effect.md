[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/GameTestClearMarkersEffect.java)

```yml
effect: gametestclearmarkers
```

> [!NOTE]
> Introduced in **4.0 Beta 14**.

> [!WARNING]
> [Deprecated](Deprecations#spell-effect-gametestclearmarkers) since **4.0 Beta 18**.



# Description:

This effect clears debug markers from the world.



# Configuration:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `viewer` | Can be: `caster`, `target`, or `position`. | String | `position` |
| `broadcast` | Removed for all players in the same world. | Boolean | `false` |
