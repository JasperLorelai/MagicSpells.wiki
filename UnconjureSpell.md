**Qualified Name:** com.nisovin.magicspells.spells.instant.UnconjureSpell

**Parent:** InstantSpell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spells/instant/UnconjureSpell.java)

**Functionality:** Removes specified items from caster's inventory.

**Configuration:**

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- | 
| items | A list of item(s) that will be unconjured. (Formatting is the same as the one on the [ConjureSpell](https://github.com/TheComputerGeek2/MagicSpells/wiki/ConjureSpell#item-formatting)) | null |



#### Example:
````yaml
unconjure:
    spell-class: ".instant.UnconjureSpell"
    items:
        - paper 64
````