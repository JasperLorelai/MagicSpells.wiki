# Stonevision Spell
#### Buff spell that turns nearby blocks into glass, client side only.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| range | The radius that blocks get turned into glass. | 4 |
| unobfuscate | If you are running a plugin that obfuscates ore, you will need to set this to true if you want the player to see the real ores when using this spell. If you don't use such a plugin, you should leave this false to save system resources. | false |
| transparent-types | A list of blocks to turn into a new block. | null |
| glass | Block to show the `transparent-types` as. | glass |


Example:
````yaml
Stonevision:
    spell-class: ".buff.StonevisionSpell"
    range: 4
    unobfuscate: false
    glass: gold_block
    transparent-types:
        - stone
        - grass
````