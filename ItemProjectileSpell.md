# Item Projectile Spell

Function: A spell throws an item like a projectile for example, throwing a block of ice as a projectile

#### Configuration:

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| item | Type of the item. | iron_sword | 
| item | Type of the item. | iron_sword | 
| item | Type of the item. | iron_sword | 
| item | Type of the item. | iron_sword | 
| item | Type of the item. | iron_sword | 
| speed | Speed the projectile launches at | 1 |  
| vert-speed | How fast upwards the projectile is launched | 0 |  
| hit-radius | The hit-radius of the projectile | 1 |  
| y-offset | From what y coordinate, relative to the caster, the projectile launches from | 0 |  
| pages | The amount of pages the book contains | n/a (must be assigned int value) |  
| gravity| Whether or not the item eventually falls to the ground | true |
| spell-on-hit-entity |Which spell to cast on the projectile colliding with an entity `players,monsters,animals| null (requires value) |
| spell-on-hit-ground|Which spell to cast on the projectile colliding with the ground| null (requires value) |

Example:
````yaml
itemprojectilepainspell:
    spell-class: ".targeted.PainSpell"
    range: 5
    damage: 6
itemprojectilefailspell:
    spell-class: ".insant.DummySpell"  
itemprojectilespell:
    spell-class: ".instant.ItemProjectileSpell"
    speed: 1
    vert-speed: 0 
    hit-radius: 1
    y-offset: 0
    spell-on-hit-entity: itemprojectilepainspell
    spell-on-hit-ground: itemprojectilefailspell
    item: iron_sword
````