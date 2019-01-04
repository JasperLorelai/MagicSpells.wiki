Instant Spell that repairs durability on items and armor.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| repair-amount | How much to repair. | 300 |  
| to-repair | A list of inventory slots to repair. See example for the list of options. |  |  
| ignore-items | A list of item type ids to ignore. |  |  
| allowed-items | A list of item type ids to repair. |  |  
| str-nothing-to-repair | The message that appears when there is nothing to repair. | Nothing to repair.
 |  

Example:
````yaml
repair:
    spell-class: ".instant.RepairSpell"
    name: repair
    spell-icon: workbench
    description: Repairs your gear.
    cast-item: book
    cooldown: 120
    repair-amount: 300
    to-repair:
        - held
        - hotbar
        - inventory
        - helmet
        - chestplate
        - leggings
        - boots
    ignore-items:
        - 259
        - 346
    cost:
        - mana 50
        - iron_ingot 2
    str-cost: 50 mana and 2 iron bars
    str-cast-self: You've repaired your gear!
    str-nothing-to-repair: You have nothing to repair. 
````