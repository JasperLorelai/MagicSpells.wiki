[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/GameTestAddMarkerEffect.java)

```yml
effect: gametestaddmarker
```

> [!NOTE]
> Introduced in **4.0 Beta 14**.

> [!WARNING]
> [Deprecated](Deprecations#spell-effect-gametestaddmarker) since **4.0 Beta 18**.



# Description:

This effect creates debug markers in the world.

![Screenshot](https://github.com/TheComputerGeek2/MagicSpells/assets/29024248/721229b4-f5e2-4757-be1b-5e1ed4e9a0d9)



# Configuration:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `name` | Displayed text. | String |  |
| `color` |  | [ARGB Color](Other-Data-Types#argb-color) | `ff000000` (black) |
| `viewer` | Can be: `caster`, `target`, or `position`. | String | `position` |
| `lifetime` | In milliseconds. | Integer | `1000` |
| `broadcast` | Sent to all players in the same world. | Boolean | `false` |
| `use-viewer-as-target` | Determines whether the viewer of the effect should be used as the "target" in expressions. | Boolean | `false` |
| `use-viewer-as-default` | Determines whether the viewer of the effect should be used for "recipient" in expressions. | Boolean | `true` |
