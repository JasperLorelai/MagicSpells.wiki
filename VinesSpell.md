A targeted spell that makes vines grow on the targeted block.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| up | How far to spread the vines up. | 3 |
| down | How far to spread the vines down. | 1 |
| width | How far to spread the vines horizontally. | 1 |
| animate-interval | Interval between spawning vines. | 0 |

Example:
````yaml
vines:
    spell-class: ".targeted.VinesSpell"
    up: 3
    down: 3
    width: 0
    animate-interval: 5
````