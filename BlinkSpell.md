# Blink Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/BlinkSpell.java)

##### Targeted spell. Warps to targeted block

**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| str-cant-blink | If the blink fails it will send this message. | You can't blink there. |
| pass-through-ceiling | Whether to pass through ceilings or not. | false |
###### Range option controls how far the caster can blink.

**Example:**
````yaml
blink:
    spell-class: ".targeted.BlinkSpell"
    range: 20
````
