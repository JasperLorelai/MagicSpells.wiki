Instant Spell that opens a portal to your marked location for a short time, which can be used multiple times and by other players.

Example:
````yaml
portal:
    spell-class: ".instant.PortalSpell"
    name: portal
    mark-spell: "mark"
    duration: 400
    teleport-cooldown: 5
    min-distance: 10
    max-distance: 0
    allow-return: true
    teleport-cost:
        - mana 10
    charge-cost-to-teleporter: false
    effect-interval: 10
    effects:
        - special particles portal .3 .5 .8 40 .5
        - special particles smoke .1 .1 .1 50 1
        
    str-no-mark: "You have not marked a location to make a portal to."
    str-too-close: "You are too close to your marked location."
    str-too-far: "You are too far away from your marked location."
````