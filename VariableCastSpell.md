**Qualified Name:** com.nisovin.magicspells.spells.instant.VariableCastSpell

**Parent:** InstantSpell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/instant/VariableCastSpell.java)

**Functionality:** Casts a spell saved to the variable's name.

**Configuration:**

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- | 
| variable-name | Name of the variable. | null |
| str-doesnt-contain-spell | Message sent to the caster when the variable-name doesn't contain a valid spell. | "You do not have a valid spell in memory" |

#### Example:
````yaml
variablecast:
    spell-class: ".instant.VariableCastSpell"
    variable-name: spell_variable
    str-doesnt-contain-spell: "You currently dont have any stored spell."
````