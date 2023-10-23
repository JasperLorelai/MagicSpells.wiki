[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/ToastEffect.java)

```yml
effect: toast
```

> [!WARNING]
> Introduced in Beta 13.



# Description:

The advancement completion message "pops up like a toast".



# Configuration:

| Option | Description | Default |
|--------|-------------|---------|
| `text` | Text of the toast. |  |
| `frame` | [Frame](https://jd.papermc.io/paper/1.20/io/papermc/paper/advancement/AdvancementDisplay.Frame.html) | `task` |
| `icon` | [Magic Item in string form](Cast-Items) | `air` |
| `broadcast` | Determines whether the toast should be broadcast to all players. | `false` |
| `use-viewer-as-target` | Determines whether the viewer of the toast should be used for targeted replacement. | `false` |
| `use-viewer-as-default` | Determines whether the viewer of the toast should be used for default variable replacement. | `true` |
