[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/CustomNameVisibilitySpell.java)

A targeted spell that sets entity's custom name visibility.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| target-state | Target state (on/off/toggle). | toggle |

Example:
````yaml
customname:
    spell-class: ".targeted.CustomNameVisibilitySpell"
    range: 20
    target-state: toggle
    can-target: nonplayers
````