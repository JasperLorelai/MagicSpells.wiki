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