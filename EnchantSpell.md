[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/instant/EnchantSpell.java)

```yml
spell-class: ".instant.EnchantSpell"
```



#  Description:

This spell allows the caster to enchant an item with the provided enchantments. You can find a list of enchantment names [here.](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)



# Configuration:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `enchantments` | List of enchantment names and their levels separated by a space. The enchantment names must be [Minecraft's names](https://minecraft.wiki/w/Enchanting#Summary_of_enchantments), but lowercase and with spaces replaced with `_` instead - jusst like the `/enchant` command uses (example below). | String List |  |
| `safe-enchants` | Whether to respect max levels and item types for an enchantment. **Since Beta 13** this option supports dynamic values through [string](Expression#string) expressions. | Boolean | `true` |


## NOTE:

This spell has no debugging on whether the enchantment is correct or not, so test it before using it in "production".



# Example:

```yml
Holy_Sword:
    spell-class: ".instant.EnchantSpell"
    enchantments:
        - unbreaking 1
        - knockback 1
        - fire_aspect 1
```
