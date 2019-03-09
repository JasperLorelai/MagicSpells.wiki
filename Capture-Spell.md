Targeted spell that allows the caster to capture a mob and a Mob Egg is dropped in its place

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| power-affects-quantity | Whether the Spell Power can affect the quantity of eggs dropped. | true |  
| add-to-inventory | Whether to add the egg to the caster's inventory rather than dropping it on the ground. | false |  
| item-name | The name of the spawned item. Use %name% to fill in the entity's name from the entity-names option in general.yml. | null |  
| item-lore | The lore (tooltip) of the spawned item. Use %name% to fill in the entity's name from the entity-names option in general.yml. | null |  
| gravity | Whether gravity should be enabled | true |  

Example:
````yaml
witherskull:
    spell-class: ".instant.WitherSkullSpell"
    charged: false
    velocity: 2.0
````