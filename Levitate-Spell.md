# Levitate Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/LevitateSpell.java)

#### Targeted spell that levitates the targeted player, following your mouse movements. Can be set to pull the target in as well.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| tick-rate | How often to pull the target towards the player's mouse. Lower numbers can cause lag, but are more accurate and steady, while higher numbers can cause the target to be thrown around somewhat. | 5 |
| duration | Time in ticks that the spell will last. | 10 |
| y-offset | Modifies the y-offset of the location. | 0 |
| min-distance | The minimum distance the target can be. Mostly used to counterbalance distance-change. | 1 | 
| max-distance | The maximum distance the target can be. | 200 |
| distance-change | How many blocks to pull the target towards the caster. | 0 |
| cancel-on-spell-cast | Whether to cancel the levitation if you cast another spell (see below). | false |
| cancel-on-item-switch | Whether to cancel the levitation if you switch items. | true |
| cancel-on-take-damage | Whether to cancel the levitation if you take damage. | true |
| spells | Spell list, used for cancel-on-spell-cast. | null |
| denied-spells | Spell list, used for cancel-on-spell-cast. | null |
| spell-tags | Spell tag list, used for cancel-on-spell-cast. | null |
| denied-spell-tags | Spell tag list, used for cancel-on-spell-cast. | null |

Example:
````yaml
Levitate:
    spell-class: ".targeted.LevitateSpell"
    tick-rate: 5
    duration: 200
    distance-change: 20
    range: 25
    min-distance: 5
    cancel-on-item-switch: true
    cancel-on-spell-cast: false
    cancel-on-take-damage: true
````

