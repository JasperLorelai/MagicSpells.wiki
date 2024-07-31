[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ext/GlowSpell.java)

```yml
spell-class: ".targeted.ext.GlowSpell"
```

> [!WARNING]
> We have reports of the spell not working since `1.20.4`, but it likely broke in earlier `1.20.x` versions. This is because **XGlow** has been abandoned. To replace it, we are working on an alternative version of the spell which won't use **XGlow**, but internal code. Note that this will likely mean that we will transition the `spell-class` to `.targeted.GlowSpell`.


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
| `color` | Determines the [color of the glow](https://jasperlorelai.eu/paperdocs/org/bukkit/ChatColor.html#enum-constant-summary) (ignore **Depricated** flags). | String | `"white"` |



# Example:

```yml
Glow:
    spell-class: ".targeted.ext.GlowSpell"
    duration: 0
    color: white  
```
