# Boss Bar
##### Shows a message on the boss bar

#### Configuration:

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| title | Title of the boss bar. | "" |
| color | Color of the boss bar (See below). | red |
| style | Style of the boss bar (See below). | solid |
| variable | Name of the variable to display on the boss bar. | "" |
| max-value | Max value for the variable. | 100 |
| duration | Duration of the boss bar. | 60 |
| progress | Progress of the boss bar. | 1 |
| broadcast | Should the boss bar be broadcasted to all players? | false |

**Boss Bar Colors**
* Pink
* Blue
* Red
* Green
* Yellow
* Purple
* White

**Boss Bar Styles**
* Solid
* Segmented_6
* Segmented_10
* Segmented_12
* Segmented_20

#### Example:
````yaml
bossbar:
    spell-class: ".instant.DummySpell"
    effects:
        eff1:
            position: caster
            effect: bossbar
            title: "&bTest Boss Bar Message!"
            color: RED
            style: SOLID
            progress: 0.75
            duration: 100
````

````yaml
variables:
    boss_bar:
        type: player
        default: 1
        min: 1
        max: 100
        permanent: false
bossbarvariable:
    spell-class: ".instant.DummySpell"
    str-cast-self: "%var:boss_bar%"
    effects:
        eff1:
            position: caster
            effect: bossbar
            title: "&eBoss Bar Variable:"
            color: GREEN
            style: SEGMENTED_20
            variable: boss_bar
            max-value: 100
            duration: 100
````