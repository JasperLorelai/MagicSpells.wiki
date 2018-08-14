Creates an expanding block nova, which casts spells on its path.

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| type | block type | water |
| relative-offset| relative offset | 0,0,0 |
| spell-on-end | requires remove-previous-blocks to be set to false, casts it when all block waves are gone | "" |
| spell | spell casted when a new wave forms | "" |
| spell-on-wave-remove | requires remove-previous-blocks to be set to true, casts on the previous removed wave | "" |
| radius | radius of the nova | 3 |
| start-radius | start radius of the nova | 0 |
| height-per-tick | height per new wave | 0 |
| expand-interval | interval between forming a new wave | 5 |
| expanding-radius-change | how big should each wave be, in blocks | 1 |
| visible-range | visible range of the nova | 20 |
| point-blank | point blank | true |
| circle-shape | whether the nova should be a circle or a square | false |
| remove-previous-blocks | whether it should remove the previous wave of blocks | true |


### Example:

````yaml
Nova:
    spell-class: ".targeted.NovaSpell"
    name: Nova
    type: water
    radius: 6
    start-radius: 0
    expand-interval: 10
    expanding-radius-change: 1
    visible-range: 80
    height-per-tick: 1
    circle-shape: true
    point-blank: true
    relative-offset: 3,1,0
    remove-previous-blocks: true
    spell: lightning
````