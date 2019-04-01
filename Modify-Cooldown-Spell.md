# Modify Cooldown Spell
#### Targeted spell that changes the cooldown of specified spells. 

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| spells | A list of spells that can be modified. Leave blank to modify all cooldowns. | null |
| seconds | Amount of seconds to remove from cooldowns. Applies before the multiplier is used. | 1 |
| multiplier | A number to multiply the cooldown by. Accepts decimal inputs. Applied after the seconds have been removed from the cooldown. | 0 |


Example:
````yaml
ModifyCooldown:
    spell-class: ".targeted.ModifyCooldownSpell"
    spells:
        - Silence
        - Disarm
        - Prayer
        - Cleanse
    seconds: 5
    multiplier: 0.3
````

