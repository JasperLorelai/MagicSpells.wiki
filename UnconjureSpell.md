**Qualified Name:** com.nisovin.magicspells.spells.instant.UnconjureSpell

**Parent:** InstantSpell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spells/instant/UnconjureSpell.java)

**Functionality:** Removes specified items from caster's inventory.

**Configuration:**

| Option | Description                                                                                      |
|--------|--------------------------------------------------------------------------------------------------|
| items  | A list of item(s) that will be spawned. (Fromatting is the same as the one on the [ConjureSpell](https://github.com/TheComputerGeek2/MagicSpells/wiki/ConjureSpell#item-formatting)) |



#### Example:
```
unconjure:
    spell-class: ".instant.UnconjureSpell"
    items:
        - paper 64