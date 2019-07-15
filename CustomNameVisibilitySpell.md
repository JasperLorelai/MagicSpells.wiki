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