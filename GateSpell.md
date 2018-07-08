# Gate Spell
##### Instant spell. Teleports you to the existing world and defined coordinates, And It's case sensitive for both the world, and coordinates


**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| world  | Which world you would tp to.  |  CURRENT  |
| coordinates  | Coordinates to teleport to.  |  SPAWN  |
| str-gate-failed  | What to say when  the teleport fails.  |  Unable to teleport.  |

**Examples:**
````yaml
Gate:
  spell-class: ".instant.GateSpell"
  name: Gate
  cast-item: book
  cooldown: 50
  cost:
    - mana 10
  str-cost: "10 mana."
  world: CURRENT
  coordinates: SPAWN
  str-gate-failed: "Unable to teleport."

````
##### Another Format for it is this just replace the x,y,z with actual numbers same for yaw and pitch but they are optional so you can remove them!.
````yaml
Gate:
  spell-class: ".instant.GateSpell"
  name: Gate
  cast-item: book
  cooldown: 50
  cost:
    - mana 10
  str-cost: "10 mana."
  world: CURRENT
  coordinates: "x,y,z,yaw,pitch"
  str-gate-failed: "Unable to teleport."

````