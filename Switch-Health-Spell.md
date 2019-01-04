Targeted spell that allows you to switch health with an enemy.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| range | How far spell can target enemies | 10 |  
| require-greater-health-percent | Whether to require that the caster have a higher health percentage than the target. | false |  
| require-lesser-health-percent | Whether to require that the caster have a lower health percentage than the target. | false |  

Example:
````yaml
switchhealth:
    spell-class: ".targeted.SwitchHealthSpell"
    range: 10
    beneficial: false
    can-target: players,nonplayers
````