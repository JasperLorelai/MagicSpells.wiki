# Volley Spell
#### Targeted spell that shoots a large number of arrows at a targeted block.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| arrows | The amount of arrows to shoot in total. | 10 |
| speed | The velocity to apply to the arrows shot. | 20 |
| spread | How wide a spray the arrows should cover. | 150 |
| fire | How long to set the targets on fire. | 0 |
| shoot-interval | Time between arrows firing, in ticks. | 0 |
| remove-delay | How long to wait before erasing the arrows that land in the ground. | 0 |
| no-target | Whether to require a target for the spell. | false |
| power-affects-arrow-count | Whether power should affect how many arrows get fired. | true |
| power-affects-speed | Whether power should affect the speed the arrows fly at. | false | 
| gravity | Whether to apply gravity to the arrows or not. | true |


Example:
````yaml
Volley:
    spell-class: ".targeted.VolleySpell"
    cooldown: 21
    range: 58
    arrows: 100
    speed: 30
    spread: 90
    start-y-offset: 0.5
    can-target: players, nonplayers, invisibles, wolves, slimes
    shoot-interval: 1
    remove-delay: 55
    cost:
        - mana 50
        - arrow 48
    str-cost: 48 arrows, 50 mana
    str-no-target: No target found.
````

