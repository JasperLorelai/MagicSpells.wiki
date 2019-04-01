# Invisibility Spell
#### Buff spell that makes you completely invisible to all players and monsters.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| prevent-pickups | Stop the caster from picking up any items while vanished. | true |
| cancel-on-spell-cast | If true, the player will reappear on casting any spells. | true |
| cancel-on-give-damage | If true, the player will reappear on giving damage. | true |
| cancel-on-take-damage | If true, the player will reappear when taking damage. | true |
| cancel-on-logout | If true, the buff will be removed when the player logs out. | false |


Example:
````yaml
Vanish:
    spell-class: ".buff.InvisibilitySpell"
    permission-name: assassin
    cooldown: 12
    cost:
        - mana 25
    use-cost:
        - mana 5
    use-cost-interval: 1
    str-cost: 25 mana, plus 5 mana per second
    toggle: true
    prevent-pickups: true
    cancel-on-give-damage: true
    cancel-on-take-damage: true
    cancel-on-logout: true
    cancel-on-spell-cast: true
    str-cast-self: "You vanish!"
    str-cast-others: "%a vanishes!"
    str-fade: "&7You are visible again."
````