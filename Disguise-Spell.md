# Disguise Spell
#### Targeted spell that disguises the target into a mob.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| entity-type | Type of the entity. | zombie |  
| duration | Duration of the disguise (in ticks). | 0 |  
| uuid | UUID of the target (used when disguising into players). | "" |  
| str-fade | Message sent to the caster when the disguise is over. | "" |
| toggle | Whether this spell can be turned off. | false |  
| riding-boat | Should the disguised target ride a boat? | false |  
| disguise-self | Whether the caster should disguise himself. | false |  
| friendly-mobs | Should mobs target the disguised target?. | true | 
| show-player-name | Whether it should show the player name. | false |
| prevent-pickups | Whether the disguised target should'nt be able to pickup items. | true |
| undisguise-on-cast | Whether the target should be undisguised on spell cast. | false |
| undisguise-on-death | Whether the target should be undisguised on death. | true |
| undisguise-on-logout | Whether the target should be undisguised on logout. | false |
| always-show-nameplate | Whether it should always show the nameplate. | true |
| undisguise-on-give-damage | Whether the target should be undisguised when it damages someone. | false  |
| undisguise-on-take-damage | Whether the target should be undisguised when it receives damage . | false |

Example:
````yaml
disguise:
    spell-class: ".targeted.DiguiseSpell"
    entity-type: zombie
    duration: 100
````