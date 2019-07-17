A targeted spell that regrows sheep's wool.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| wool-color | Color of the wool. | "" |
| force-wool-color | Should it force the wool's color? | false |
| random-wool-color | Should it make the wool color random? | false |

Example:
````yaml
RegrowSpell:
    spell-class: ".targeted.RegrowSpell"
    force-wool-color: true
    wool-color: white
````