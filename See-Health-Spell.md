# See Health Spell
#### Buff spell that allows you to see your target's health bar

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| bar-size | Size of the health bar | 20 |
| update-interval | The interval between the bar update | 5 |
| symbol | Symbol used to create the bar | "=" |

Example:
````yaml
SeeHealth:
    spell-class: ".buff.SeeHealthSpell"
    cooldown: 300
    duration: 60
    symbol: "="
    bar-size: 20
    update-interval: 5
    str-fade: You cant see health bars anymore.
````