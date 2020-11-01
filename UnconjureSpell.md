**Qualified Name:** com.nisovin.magicspells.spells.instant.UnconjureSpell

**Parent:** InstantSpell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/instant/UnconjureSpell.java)

**Functionality:** Removes specified items from caster's inventory including the hovered item.

### Configuration:
| Option | Description |
| ------ | ----------- |
| items | A list of items that should be unconjured. Quantity can be specified by separating it by a space from the item to make it match against stacks instead. | null |



#### Example:
````yaml
unconjure:
    spell-class: ".instant.UnconjureSpell"
    items:
        - paper 64
````