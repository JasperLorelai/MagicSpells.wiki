[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/OffhandCooldownSpell.java)

> This spell extends its options from [[Instant Spell]].
```yml
spell-class: ".OffhandCooldownSpell"
```



# Description:

This spell displays the cooldown of the configured spell as item amount in the player's offhand slot. Players are added to the spell's tracking list upon casting, and removed upon death, logging out, or plugin reload.



# Configuration:

| Option | Description | Default |
|:-------|:------------|:-------:|
| `item` | The item is placed in the slot and used to display the cooldown. Can be [[Magic Item String]] or [[Magic Item Config]]. | `"stone"` |
| `spell` | The spell to display the cooldown of. |  |



# Example:

```yml
offhandcooldown:
  spell-class: ".OffhandCooldownSpell"
  item: stone
  spell: prayer
```
