Spell used to create walls.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| wall-width | The spell cast on hit. | 5 |  
| wall-height | Radius around projectile that will be collided with. | 3 |  
| wall-depth | Radius of vertical collision. | 1 |  
| wall-type | Starting position of the beam according to caster's location. | brick |  
| wall-duration | Rotation of the beam over time and distance to the degree given. | 15 |  
| range | Starting position horizontally. | 3 |  

Example:
````yaml
wall:
    spell-class: ".instant.WallSpell"
    name: wall
    spell-icon: brick
    description: Creates a temporary wall to block your enemies.
    cast-item: stick
    cooldown: 15
    range: 3
    wall-width: 5
    wall-height: 3
    wall-depth: 1
    wall-type: brick
    wall-duration: 15
    cost:
        - mana 12
        - stone 2
    str-cost: 12 mana and 2 stone
    str-no-target: Unable to create a wall.
````
