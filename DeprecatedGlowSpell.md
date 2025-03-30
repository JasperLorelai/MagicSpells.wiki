[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ext/GlowSpell.java)

```yml
spell-class: ".targeted.ext.GlowSpell"
```

> [!WARNING]
> The spell has stopped working since early `1.20.x` versions because **XGlow** has been abandoned. This spell has been deprecated **since 4.0 Beta 17**, and as an alternative we have added a [`GlowSpell`](GlowSpell) that relies on our own glow code.


# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

[ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) and [XGlow](https://github.com/Xezard/XGlow) are required for this spell to work. This spell causes the entity to glow.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `duration` | Duration specified in ticks before the glow expires. Set to 0 to define an infinite duration. | Integer | `0` |
| `power-affects-duration` | **Since 4.0 Beta 13.** | Boolean | `true` |
| `color` | Determines the [color of the glow](https://jasperlorelai.eu/paperdocs/-/org/bukkit/ChatColor.html) (ignore **Deprecated** flags). | String | `"white"` |



# Example:

```yml
Glow:
    spell-class: ".targeted.ext.GlowSpell"
    duration: 0
    color: white  
```
