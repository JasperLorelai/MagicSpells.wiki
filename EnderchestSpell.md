[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/instant/EnderchestSpell.java)

```yml
spell-class: ".instant.EnderchestSpell"
```


# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

The EnderChest spell is an instant spell that Opens the enderchest inventory of the caster. the player has the permission `magicspells.advanced.<internalSpellName>` and spell cast arguments are passed either with [the cast command](Commands#ms-cast-self-spell--ppower-spellargs) or [subspell `args`](Cast-arguments#args) then the caster will open the enderchest of the player passed as the first argument.



# Example:

```yml
Enderchest:
    spell-class: ".instant.EnderchestSpell"
    cast-item: blaze_rod
    description: Opens your ender chest inventory.
    cooldown: 60
```
