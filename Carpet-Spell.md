Walk on a flying carpet of glass. This spell can be glitchy. Use Windwalk Spell as an alternative.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| radius | Radius of blocks the platform is | 1 |  
| block | What the platform is made of | carpet:0 |  
| duration | How fast the projectile travels. | 0 | 
| circle | How fast the projectile travels. | false | 
| spell-on-touch | Spell that is called when the platform touches an entity | null | 
| touch-check-interval | how many ticks should trigger a check if an entity is touching the platform | 3 | 
| remove-on-touch | Should the platform be removed if something touches the platform | true | 

Example:
````yaml
carpet:
    spell-class: ".buff.CarpetSpell"
    name: carpet
    spell-icon: thin_glass
    description: Lets you walk on a platform of glass.
    cast-item: book
    cooldown: 30
    cancel-on-logout: true
    cancel-on-teleport: true
    size: 2
    cost:
        - mana 50
        - feather 5
    use-cost:
        - mana 20
        - feather 1
    use-cost-interval: 50
    str-cost: 50 mana, 5 feathers, plus 20 mana and 1 feather every 50 blocks
    str-cast-self: You are now walking on a platform of glass!
    str-cast-others: "%a is now walking on a platform of glass!"
    str-fade: Your magical glass platform disappears.
````