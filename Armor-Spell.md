# Armor Spell
#### Buff spell that summons armor to the caster.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| permanent | Whether the armor is permanent, or temporary. If permanent, it will be removable, and if temporary, it will not be able to be taken off for the duration. | false |
| replace | Whether the conjured armor should replace any armor the caster currently has on. If this is not enabled, and there is ANY armor currently equipped, the spell will not be able to be cast. | false |
| duration | How long the spell lasts in seconds. | 0 |
| helmet | The helmet to conjure to the player. For information about magicspells item syntax, please check the [predefined items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Predefined-Items) page. | "" |
| chestplate | The chestplate to conjure to the player. For information about magicspells item syntax, please check the [predefined items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Predefined-Items) page. | "" |
| leggings | The leggings to conjure to the player. For information about magicspells item syntax, please check the [predefined items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Predefined-Items) page. | "" |
| boots The boots to conjure to the player. For information about magicspells item syntax, please check the [predefined items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Predefined-Items) page. | "" |
| str-lore-text | String option that defines the line of lore to display on any conjured armor piece. | "Conjured" |
| str-has-armor | String message to send if the caster already has armor on and replace is not set to true. | "You cannot cast this spell if you are wearing armor." |


Example:
````yaml
BloodyArmor:
    spell-class: ".buff.ArmorSpell"
    chestplate: 299#FF0000;protection_explosions-2
    leggings: 300#FF0000;protection_explosions-2
    boots: 301#FF0000;protection_explosions-2
    toggle: false
    duration: 60
    replace: true
    permanent: true
````

