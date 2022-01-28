[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/SwitchHealthSpell.java)

Targeted spell that allows you to switch health with an enemy.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| require-greater-health-percent | Whether to require that the caster have a higher health percentage than the target. | false |  
| require-lesser-health-percent | Whether to require that the caster have a lower health percentage than the target. | false |  

Example:
````yaml
switchhealth:
    spell-class: ".targeted.SwitchHealthSpell"
    range: 10
    can-target: players,nonplayers
````