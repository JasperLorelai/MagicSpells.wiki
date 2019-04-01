# Haste Spell
#### Buff spell that heavily increases the caster's sprint speed.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| effect-strength | How strong the speed granted is. | 3 |
| boost-duration | The maximum amount of time the speed effect lasts before it expires (in ticks), even if the player is still sprinting. | 300 |


Example:
````yaml
haste:
    spell-class: ".buff.HasteSpell"
    effect-strength: 3
    boost-duration: 300
    duration: 60
    cost:
        - 331 3
    str-cost: 3 redstone
    str-cast-self: You gain unnatural speed!
    str-cast-others: "%a gains unnatural speed!"
    str-fade: You lose your unnatural speed.
````