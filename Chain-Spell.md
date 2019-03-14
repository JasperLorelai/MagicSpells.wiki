A targeted spell that will bounce from target to target.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| spell | The spell to cast on each target. | heal |  
| bounces | Number of times this spell should bounce. | 3 |  
| bounce-range | How far to look for a bounce target. | 8 | 
| interval | The interval between bounces, in server ticks. | 10 | 
| beneficial | 	Whether this is a beneficial spell. | true | 
| target-players | Whether to target players. | true |  
| target-non-players | Whether to target non-players. | false |  

Example:
````yaml
firechain:
    spell-class: ".targeted.ChainSpell"
    spell: pain
    bounces: 5
    bounce-range: 30
    interval: 10
    beneficial: false
    target-players: false
    target-non-players: true
    effects:
        - line particleline 0.25 flame 0.2 0.2 0.1 10 0.5
````