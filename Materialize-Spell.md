# Materialize Spell
#### Materialize a block or pattern of blocks.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| block-type | The type of block to materialize. | stone |
| reset-delay | How long to wait before removing the materialized block. Set to 0 for permanent placement. | 0 |  
| falling | Whether to make the materialized block falling (apply sand physics). | false |
| apply-physics | Whether to make the summoned block use normal physics. (Sand and gravel would fall, sugar cane would require sand/grass and water, etc.) | true |
| play-break-effect | Play the block break effect of the materialized block. | true |
| use-pattern | Enables the use of patterns. | false |
| area | Define an area of blocks to materialize. | 1x1 |
| height | Define the area's height to materialize. | 1 |
| fall-height | Change how high falling blocks fall from. | 0.5 |
| patterns | Define a list of blocks to be used per row. If there are more rows than pattern lists, it will repeat. It will go through until the pattern lists are all used up. | null |
| restart-pattern-each-row | Explanation listed below the config option boxes, as it's too long to fit in here. | false |
| randomize-pattern | Literally randomize a row's pattern. | false | 
| stretch-pattern | Generates 1 floor, then stretches that result until the height is reached. | false |

## Restart patterns each row: 
Normally, the pattern continues through if it has been reset. 41,42 pattern will continue within a 3x3 becoming...

```
41,42,41
42,41,42
41,42,41
```

This options makes it...

```
41,42,41
41,42,41
41,42,41
```


Example:
````yaml
Materialize:
    spell-class: ".targeted.MaterializeSpell"
    block-type: stone
    reset-delay: 0
    falling: false
    apply-physics: true
    play-break-effect: true
````