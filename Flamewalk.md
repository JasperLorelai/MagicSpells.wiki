# Flamewalk
#### Buff spell that lights nearby targets on fire.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| range | The area of effect to light things on fire from. | 8 |
| fire-ticks | How long the fire should last, in ticks. | 80 |
| tick-interval | How often to set new fires. | 100 |
| target-players | Normally, this is a general config option, but for some reason, this spell has it default to false. Make sure to add this option as true if you want to target players. | false |


Example:
````yaml
Flamewalk:
    spell-class: ".buff.FlamewalkSpell"
    range: 8
    fire-ticks: 80
    tick-interval: 100
    target-players: true
````