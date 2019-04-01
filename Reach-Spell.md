# Reach Spell
#### Buff spell that lets you place and (instantly) destroy blocks for a time.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| range | The range, in blocks, which the caster can now place and break. | 15 |
| consume-blocks | Whether to use blocks in the player's inventory as a cost for placement. | true |
| drop-blocks | Whether broken blocks should drop as items. | true |
| disallowed-break-blocks | A list of blocks that are not allowed to be broken by this spell. | null |
| disallowed-place-blocks | A list of blocks that are not allowed to be placed by this spell. | null |


Example:
````yaml
Reach:
    spell-class: ".buff.ReachSpell"
    range: 15
    consume-blocks: true
    drop-blocks: true
    disallowed-break-blocks: 
        - bedrock
        - obsidian
    disallowed-place-blocks:
        - lava
        - water
        - tnt
````