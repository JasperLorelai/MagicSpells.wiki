[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/TreeSpell.java)

A targeted spell that makes a tree grow at the targeted location.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| tree-type | Type of the tree. (see below) | tree |
| animation-speed | Speed of the tree grow animation. | 20 |

Tree types:
  - tree
  - big_tree
  - redwood
  - tall_redwood
  - birch
  - jungle
  - small_jungle
  - cocoa_tree
  - jungle_bush
  - red_mushroom
  - brown_mushroom
  - swamp
  - acacia
  - dark_oak
  - mega_redwood
  - tall_birch
  - chorus_plant

Example:
````yaml
growtree:
    spell-class: ".targeted.TreeSpell"
    tree-type: redwood
````