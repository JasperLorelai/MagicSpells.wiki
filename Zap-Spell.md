# Zap Spell
#### Targeted spell that instantly breaks the block the caster is looking at.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| allowed-block-types | A list of allowed block types to break. | null |
| disallowed-block-types | A list of block types not allowed to be broken. | "bedrock, lava, stationary_lava, water, stationary_water" |
| drop-block | Whether to drop the block or not. | false |
| drop-normal | Whether to drop the normal type of that block. | true |
| play-break-effect | Whether to play the block break effect when casting. | true |
| str-cant-zap | String message to send when the caster is unable to zap the targeted block. | "" |


Example:
````yaml
Zap:
    spell-class: ".targeted.ZapSpell"
    allowed-block-types: "stone, grass, dirt"
    drop-block: true
    play-break-effect: false
    str-cant-zap: "You can't zap that block!" 
````

