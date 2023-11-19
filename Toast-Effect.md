[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/ToastEffect.java)

```yml
effect: toast
```

> [!WARNING]
> Introduced in Beta 13.



# Description:

The advancement completion message "pops up like a toast".



# Configuration:

Some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `text` | Text of the toast. | [Rich Text](Expression#rich-text) |  | `true` |
| `frame` |  | [Frame](https://jd.papermc.io/paper/1.20/io/papermc/paper/advancement/AdvancementDisplay.Frame.html#enum-constant-summary) | `"task"` | `true` |
| `icon` |  | [Magic Item in string form](Cast-Items) | `"air"` | `false` |
| `broadcast` | Determines whether the toast should be broadcast to all players. | Boolean | `false` | `true` |
| `use-viewer-as-target` | Determines whether the viewer of the toast should be used for targeted replacement. | Boolean | `false` | `true` |
| `use-viewer-as-default` | Determines whether the viewer of the toast should be used for default variable replacement. | Boolean | `true` | `true` |
