# EnderchestSpell

### Description:
The EnderChest spell is an instant spell that Opens the enderchest inventory of the caster.

If the caster has the `magicspells.advanced.enderchest` permission, they can specify a player name to open that player's ender chest instead. Example: `/cast enderchest Yu_Tah`

### Configuration Options:
**N/A**

----

## Spell Default

````yaml
Enderchest:
    spell-class: ".instant.EnderchestSpell"
    name: Enderchest
    cast-item: blaze_rod
    description: Opens your ender chest inventory.
    cooldown: 60
````