[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/EntitySilenceSpell.java)

A targeted spell that toggles mob sounds.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| target-state | Target state (on/off/toggle). | toggle |

Example:
````yaml
sound:
    spell-class: ".targeted.EntitySilenceSpell"
    range: 20
    target-state: toggle
    can-target: nonplayers
````