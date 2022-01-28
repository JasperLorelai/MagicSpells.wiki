[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/CollisionSpell.java)

A targeted spell that sets entity collision.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| target-state | Target state (on/off/toggle). | toggle |

Example:
````yaml
collision:
    spell-class: ".targeted.CollisionSpell"
    range: 20
    target-state: toggle
    can-target: nonplayers
````