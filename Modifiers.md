Modifiers allow a certain action to take place when a certain condition is met upon a spell being cast.
## Conditions 

[(Source)](https://github.com/TheComputerGeek2/MagicSpells/tree/master/src/com/nisovin/magicspells/castmodifiers/conditions)

| Condition Name | Description | Value (multiple values can be set, separated by commas) |
| -------------- | --------------- | -------------- |
| absorptionlessthan | If the absorption hearts are less than X amount. |  |
| absorptionmorethan | If the absorption hearts are more than X amount. |  |  |
| abstractworldguard | |  | |  |
| abstractworldguardflag | |  | |  |
| age | If the age of the target is either Baby or Adult. This option only works on mobs.| ``baby`` / ``adult`` |
| alivelessthan | |  | |  |
| alivemorethan | |  | |  |
| behindtarget | |  | |  |
| biome | |  | |  |
| blocking | If the player is blocking with a shield.|  | |  |
| buffactive | If the player is presently affected by a [BuffSpell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-List#buff-spells) named X. |  |  |
| canpickupitems | |  | |  |
| chance | |  | |  |
| customnamevisible | |  | |  |
| day | |  | |  |
| disguised | If the player is presently disguised using a [DisguiseSpell](https://github.com/TheComputerGeek2/MagicSpells/wiki/DisguiseSpell) (named X?) | |  |
| distancelessthan | |  | |  |
| distancemorethan | |  | |  |
| durabilitymorethan | |  | |  |
| durabilitylessthan | |  | |  |
| elevationabove | |  | |  |
| elevationbelow | |  | |  |
| entitytype | |  | |  |
| facing | |  | |  |
| falling | If the player is falling. | |  |
| flying | If the player is flying. | |  |
| foodabove | If the player's hunger level is above X value. |  |
| foodbelow | If the player's hunger level is below X value. |  |
| gliding | If the player is gliding with an elytra.|  | |  |
| griefpreventionisowner | |  | | Checks if the ``player`` target is the owner of the claim at the current location. |
| hasitem | If the player has X item in their inventory. | |  |
| hasitemlessthan | If the player has less than X of Y item in their inventory. | |  |
| hasitemmorethan | If the player has more than X of Y item in their inventory. | |  |
| hasitemprecise | If the player has X predefined item in their inventory. | |  |
| hasmark | |  | |  |
| healthabove | If the player's health is above X amount. | |  |
| healthbelow | If the player's health is below X amount. | |  |
| holding | If the player is holding X item in their hand. | |  |
| holdingprecise | If the player is holding X predefined item in their hand. | |  |
| inblock | |  | |  |
| incuboid | |  | |  |
| innomagiczone | |  | |  |
| inregion | |  | |  |
| inworld | |  | |  |
| lastdamagetype | |  | |  |
| lastlifelongerthan | |  | |  |
| lastlifeshorterthan | |  | |  |
| leapingcondition | |  | |  |
| levelabove | |  | |  |
| levelbelow | |  | |  |
| lightlevelabove | |  | |  |
| lightlevelbelow | |  | |  |
| lookingatblock | |  | |  |
| magicxpabove | |  | |  |
| magicxpbelow | |  | |  |
| manaabove | |  | |  |
| manabelow | |  | |  |
| moneylessthan | |  | |  |
| moneymorethan | |  | |  |
| moonphase | |  | |  |
| multi | |  | |  |
| name | |  | |  |
| namepattern | |  | |  |
| night | |  | |  |
| offhand | |  | |  |
| onblock | |  | |  |
| oncooldown | |  | |  |
| onfire | |  | |  |
| onground | |  | |  |
| onleash | |  | |  |
| onsameteam | |  | |  |
| onteam | |  | |  |
| openslotslessthan | |  | |  |
| openslotsmorethan | |  | |  |
| outside | |  | |  |
| overblock | |  | |  |
| oxygenabove | If the player's oxygen level is above X value. | |  |
| oxygenbelow | If the player's oxygen level is above X value. | |  |
| oxygenequals | |  | |  |
| permission | |  | |  |
| pitchabove | |  | |  |
| pitchbelow | |  | |  |
| playercountabove | |  | |  |
| playeronline | |  | |  |
| pluginenabled | |  | |  |
| potioneffect | |  | |  |
| powerequals | |  | |  |
| powergreaterthan | |  | |  |
| powerlessthan | |  | |  |
| rainingcondition | |  | |  |
| receivingrsstrongerthan | |  | |  |
| receivingrsweakerthan | |  | |  |
| richerthan | |  | |  |
| riding | |  | |  |
| roof | |  | |  |
| rotationabove | |  | |  |
| rotationbelow | |  | |  |
| saturationabove | |  | |  |
| saturationbelow | |  | |  |
| sneaking | If the player is sneaking. | | 
| spellbeneficial | |  | |  |
| spellcaststate | |  | |  |
| spelltag | |  | |  |
| sprinting | If the player is sprinting. | | 
| storm | |  | |  |
| targetmaxhealthgreaterthan | |  | |  |
| targetmaxhealthlessthan | |  | |  |
| targeting | |  | |  |
| testforblock | |  | |  |
| thundering | |  | |  |
| time | |  | |  |
| underblock | |  | |  |
| uptime | | | |  |
| variablecompare | |  | Compares two variables against each other | ``variablename:variablename``,``variablename<variablename``,``variablename>variablename`` |
| variableequals | If a variable is equal to X value. | ``variablename:number`` |
| variablelessthan | If a variable is less than X value. | ``variablename:number`` |
| variablematches | Checks if the ``caster`` has a variable equal to the ``target``. | ``variablename`` |
| variablemorethan | If a variable is more than X value. | ``variablename:number`` |
| variablestringequals | If a variable string is equal to X value.  | ``variablename:string`` |
| wearing | |  | |  |
| wearinginslot | |  | |  |
| wearingprecise | |  | |  |
| worldguardbooleanflag | |  | |  |
| worldguardregionmembership | |  | |  |
| worldguardstateflag | |  | |  |
| yawabove | |  | |  |
| yawbelow | |  | |  |


## Actions

[(Source)](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/castmodifiers/ModifierType.java)

| Action Name | Description | Value (multiple values can be set, separated by commas) |
| -------------- | --------------- | -------------- |
| required | The spell will be cancelled if the preceding condition is not met. | n/a |
| denied | The spell will be cancelled if the preceding condition is met.  | n/a |
| power |  |  |  |
| addpower |  |  |  |
| cooldown |  |  |  |
| reagents|  |  |  |
| stop|  |  n/a |
| continue|   | n/a |
| cast_time|  |  | |
| cast| Another spell will be cast in addition to the first if the preceding condition is met. |  ``spellname`` |
| castinstead| The spell will be cancelled if the preceding condition is met and another spell will be cast instead. | ``spellname`` |
| variable|  | ``variablename`` |
| string|  |  |  |

## Examples
