# Lightning Spell
#### Targeted spell that casts a lightning strike on the targeted block or player.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| require-entity-target | Whether to require a target to strike the lightning bolt on, or to target the ground. | false |
| additional-damage | The amount of damage to deal on the secondary hit that comes with vanilla lightning strikes. | 0 |
| no-damage | Whether the initial strike should deal damage or not. | false |
| charge-creepers | Whether the bolt should be able to charge creepers. | true |
| zap-pigs | Whether the bolt should be able to turn pigs into zombie pigmen. | true |


Example:
````yaml
Lightning:
    spell-class: ".targeted.LightningSpell"
    require-entity-target: false
    additional-damage: 5
    no-damage: false
    charge-creepers: true
    zap-pigs: true
````

