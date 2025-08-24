[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/NovaEffect.java)

```yml
effect: nova
```



# Description:

Creates an expanding block nova



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `type` | [Block data](Other-Data-Types#block-data) | String | `"fire"` | `true` |
| `types` | [Block data](Other-Data-Types#block-data) that will be randomly appearing. | String List |  | `false` |
| `range` | Display range of the nova. | Integer | `20` | `true` |
| `radius` | Radius of the nova. | Integer | `3` | `true` |
| `start-radius` | The starting radius of the nova. | Integer | `0` | `true` |
| `height-per-tick` | Height per new wave. | Integer | `0` | `true` |
| `expand-interval` | Interval between forming a new wave. | Integer | `5` | `true` |
| `expanding-radius-change` | How big should each wave be, in blocks. | Integer | `1` | `true` |
| `circle-shape` | If set to true, nova will form a circle, if set to false, a square. | Boolean | `false` | `true` |
| `remove-previous-blocks` | Whether it should remove the previous wave of blocks. | Boolean | `true` | `true` |
| `fake-blocks` | **Since 4.0 Beta 18.** If set to `false`, real blocks will be placed instead of "packet" blocks that disappear when right-clicked. | Boolean | `true` | `true` |



# Example:

```yml
nova:
    spell-class: ".instant.DummySpell"
    effects:
        eff1:
            position: caster
            effect: nova
            range: 1
            type: stone
            start-radius: 1
            expanding-radius-change: 1
            radius: 10
            circle-shape: true
            expand-interval: 4
```
