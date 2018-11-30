Spell used to create walls.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| wall-width | How many blocks wide. | 5 |  
| wall-height | Height of the wall. | 3 |  
| wall-depth | How thick the wall is. | 1 |  
| wall-type | Block type wall is made of. | brick |  
| wall-duration | how many seconds wall is activated for. | 15 |  
| range | how far the wall should be placed from where you cast it. | 3 |  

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
