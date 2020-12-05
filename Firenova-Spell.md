Instant spell that summons an expanding ring of fire around the player

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| tick-speed | Measure the diffusion velocity in server ticks | 10 |  
| burn-tall-grass | Whether the nova should destroy tall grass blocks it encounters while expanding. | true |  

Example:
````yaml
firenova:
    spell-class: ".instant.FirenovaSpell"
    name: firenova
    spell-icon: blaze_powder
    description: Summon an expanding ring of fire.
    cast-item: bone
    cooldown: 10
    range: 5
    tick-speed: 10
    burn-tall-grass: true
    check-plugins: true
    cost:
        - mana 15
    str-cost: 15 mana
    str-cast-self: You summon an expanding ring of fire.
    str-cast-others: "%a summons an expanding ring of fire."
````