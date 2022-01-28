# Disarm Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/DisarmSpell.java)

##### Targeted spell that removes the target's held item.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| disarmable-items | List option. List every item you want to be disarmable via this spell. Leave blank to disarm all items. | null |  
| disarm-duration | How long the disarm lasts in ticks. If dont-drop is false, will prevent the item from being picked back up by the target for the duration. | 100 |  
| dont-drop | If true, the item will simply vanish, then reappear in the chosen slot. If false, the item will drop on the ground and have to be picked up again by the target. | false |  
| prevent-theft | If true, this will prevent anyone but the targeted player from picking up the dropped item. | true |  
| str-invalid-item | String message, sent to the caster if the target's held item cannot be disarmed. | "Your target could not be disarmed." |  

Example:
````yaml
Disarm:
    spell-class: ".targeted.DisarmSpell"
    cooldown: 15
    disarm-duration: 100
    dont-drop: true
    prevent-theft: true
    range: 10
    cost:
        - mana 40
    str-cost: 40 mana
    str-no-target: "No target."
    str-invalid-item: "Your target could not be disarmed."
    str-cast-self: "You disarmed %t."
    str-cast-target: "%a disarms you."
    disarmable-items:
        - blaze_rod
        - stick
        - book
        - bone
        - wood_sword
        - wood_pickaxe
        - golden_apple
        - pumpkin_seeds
````

