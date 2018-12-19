# EnchantSpell

###  Description:
This spell allows the caster to enchant an item with the provided enchantments.You can find a list of enchantment names [here.](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)

**Qualified Name:** _com.nisovin.magicspells.spells.instant.EnchantSpell_

**Parent:** _InstantSpell_

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spells/instant/EnchantSpell.java)

### Configuration Options:
<table>
  <tr>
    <th>Option</th>
    <th>Description</th>
    <th>Default Value</th>
  </tr>
  <tr>
    <td>enchantments</td>
    <td>Which enchantments to use for the spell, and what level they are</td>
    <td>null</td>
  </tr>
</table>

### Spell Example

```
Holy_Sword:
     spell-class: ".instant.EnchantSpell"
     enchantments:
          DAMAGE_ALL: 5
          DAMAGE_UNDEAD: 3
          KNOCKBACK: 2
```

### Notes:
The formatting for the enchantment list is unlike most other spells, which may have you do something like:
```
enchantments:
     - "DAMAGE_ALL 5"
```

It even differs from how enchantments are done on predefined items. Because of this, it may end up confusing even skilled users of the plugin, based on their assumptions of how it should work.