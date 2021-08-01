# Glow Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ext/GlowSpell.java)

### Description:

Targeted spell. Causes the entity to glow, depending on the options below.

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| toggle | Defines whether the spell can be deactivated while it's still active. It will only apply cooldown when its duration fades. | false |
| duration | Duration specified in seconds before the glow expires. Set to 0 to define an infinite duration. | 0 |
| client-side | Determines if the glow is handled by the client or the server. | false |
| visible-to-target | Determines if the target can see the glow or not. | false |
| color | Determines the color of the glow. Alternatively, "none" resets the color. | white |

[ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) and [GlowAPI](https://github.com/metalshark/GlowAPI/) are required for this spell to work.
Color names can be found [here](https://papermc.io/javadocs/paper/1.16/org/bukkit/ChatColor.html)!

#### Example:
```yaml
Glow:
    spell-class: ".targeted.ext.GlowSpell"
    toggle: false
    duration: 0
    client-side: false
    visible-to-target: true
    color: white  
```