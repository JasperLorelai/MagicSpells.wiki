# Mount Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/MountSpell.java)

#### Targeted spell that makes you ride your target. 

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| duration | Duration of the spell (in ticks). | 0 |
| reverse| Should the target ride you instead? | false |

Example:
````yaml
Mount:
    spell-class: ".targeted.MountSpell"
    duration: 200
````

