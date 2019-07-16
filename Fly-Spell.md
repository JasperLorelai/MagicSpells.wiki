A targeted spell that sets player's flying state.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| target-state | Target state (on/off/toggle). | toggle |

Example:
````yaml
fly:
    spell-class: ".targeted.FlySpell"
    range: 20
    target-state: toggle
    can-target: players
````