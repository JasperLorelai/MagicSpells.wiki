# Configuration
Please be aware that this page has not been created fully yet. Be patient, and for now, take a look at the [spell list](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-List) section! Thank you for your support!

#### On this page:

* [General Configuration](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#general-configuration)
* [Mana Configuration](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#mana-configuration)
* [Spell Configuration (Unfinished)](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#spell-configuration)
* Spell Copies
* No Magic Zones


# General Configuration  
#### This section details the `general.yml` file and all the options within it. The default `general.yml` can be found [here](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/general.yml).

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| debug | Turns on the debug feature. This will print out a lot of extra information in console when using the plugin. | false |
| debug-level | This determines how much debug information should be printed. Scale of 1 to 4, with 1 being only the most basic debug info, and 4 being absolutely everything. | 3 |
| enable-error-logging | This will turn on or off the error logging feature. While on, any errors that occur will generate a file in an errors folder. You may want to turn this off if you run into a spell generating errors at incredibly fast speeds, as it can cause a massive amount of error files to pile up if you don't take care of the issue fast. | true |
| enable-stat-collection | Allows collection of some information about your server to the magicspells dev's. This information is used purely for review purposes and is preferred to be kept enabled so that we can continue to improve the plugin. | true |
| enable-volatile-features | **Need explanation** | true |
| enable-tab-completion | This is a feature that will allow you to press tab to auto-complete your commands with certain inputs, such as spells from your list. | true |
| str-cast-usage | This is a string message for the basic help command if you improperly use the /cast command. It is reccomended you don't change the format of this too much. | Usage: /cast \<spell\>. Use /cast list to see a list of spells. |
| str-unknown-spell | The string message sent if a player attempts to cast a spell they don't know. | You do not know a spell with that name. |
| str-spell-change | The string message sent when a player switches between spells on a bound item. | You are now using the %s spell. |
| str-spell-change-empty | The string message sent when the player switches to no spell at all. Requires allow-cycle-to-no-spell to be set to true. | You are no longer using a spell. |
| str-on-cooldown | The default cooldown message. | That spell is on cooldown (%c seconds remaining). |
| str-missing-reagents | The string message for when a player does not have the right reagents available to cast a spell. | You do not have the required reagents for that spell. |
| str-cant-cast | The string message for if a player is unable to cast a spell for some reason. | You can't cast that spell right now. |
| str-wrong-world | The string message for when a player attempts to cast a spell that is not permitted in that world by the spell's config. | You cannot cast that spell here. | 
| str-console-name | The name to use for console in any string arguments. | Admin |
| text-color | The default color for magicspells. Accepts numbers 0 through 9, and letters a through f. | 3 |
| broadcast-range | The range in blocks that certain string messages in spells should broadcast, such as str-cast-others. | 20 |
| spell-icon-slot | **Need Explanation** | -1 |
| seperate-player-spells-per-world | Whether to create seperate spellbooks for a player per world. This would allow you to have different kinds of spell sets per world. | false |
| allow-cycle-to-no-spell | The option to let players cycle to "no spell" on any bound item. | false |
| always-show-message-on-cycle | The option to always show str-spell-change when cycling through spells. | false |
| only-cycle-to-castable-spells | This option determines whether the player will be able to scroll through all spells bound to that item, or only the ones that they know. | true |
| allow-cast-with-fist | This allows players to bind things to their fist. | false |
| cast-with-left-click | This option, if true, will force default casting to be done through left clicking. | true |
| cast-with-right-click | This option, if true, will force default casting to be done through right clicking. | false |
| cycle-spells-with-offhand-action | **Need Explanation** | false |
| ops-have-all-spells | Whether to give opped players all the spells in the game. | true |
| ops-ignore-reagents | Whether to let opped players ignore all costs. | true |
| ops-ignore-cooldowns | Whether to let opped players ignore all cooldowns. | true |
| ops-ignore-cast-times | Whether to let opped players ignore all cast times. | true |
| default-all-perms-false | Whether to negate all permissions by default so that you can set which ones you'd like to have given to all players yourself. | false |
| ignore-default-bindings | Whether to ignore all set cast-item options in spells. | false |
| ignore-cast-item-enchants | If true, cast items will be used regardless of what enchantments are on them. If cast-item is a stick, all sticks will work, even if they have enchantments on them. | true |
| ignore-cast-item-names | Whether to ignore named cast items. If cast-item is a stick, all sticks, regardless of their name, will work. If disabled, you can use colored names to differentiate cast items. | false |
| ignore-cast-item-durability | A list of items to ignore durability on when looking at cast items. | \[ 268, 269, 270, 271, 283, 284, 285, 286, 290, 294, 314, 315, 316, 317 \] |
| los-transparent-blocks | A list of blocks that count as "transparent" in line of sight dependent spells, such as targeted spells. It also determines whether beam and particle projectiles (among others) will go through the blocks listed. | \[ 0, 27, 28, 31, 32, 37, 38, 39, 40, 50, 51, 55, 63, 65, 66, 68, 69, 70, 72, 75, 76, 77, 78, 93, 94, 106, 111 \] |
| global-cooldown | A length of time, determined in milliseconds, to force players to wait between casting any and all spells. A value of 500 equals half a second. | 500 |
| check-world-pvp-flag | Whether to check if pvp is enabled in a world before harming another player. | true |
| cast-on-animate | **Need Explanation** | false |
| use-exp-bar-as-cast-time-bar | Whether to use the exp bar as a cast time bar. When waiting for a cast time to go through, the bar will slowly move from left to right as if being filled with exp. It will revert to its normal state after the spell has been cast. | true |
| cooldowns-persist-through-reload | Whether to force cooldowns to remain as they were through a reload of the plugin. | true |
| allow-anticheat-integrations | If enabled, will allow compatible anticheat plugins to hook into magicspells for better usage. | false |
| ignore-grant-perms-fake-value | **Need Explanation** | true |

#### The section below is a list of entity-names. They are used in strings to represent names of entities by default.
````yaml
entity-names:
    zombie: an ugly zombie
    skeleton: a scary skeleton
    spider: a spider
    cavespider: a nasty little spider
    creeper: a creepy creeper
    slime: a slimy blob
    wolf: a wolf
    snowman: a snow golem
    villager: an innocent villager
    enderman: Mr. Enderman
    silverfish: a slimy silverfish
    ghast: a ghast
    pigzombie: a pig zombie
    blaze: a blaze
    lavaslime: a magma slime
    giant: the giant
    enderdragon: the ender dragon
    cow: a cow
    sheep: a sheep
    pig: a smelly pig
    chicken: a duck
    mushroomcow: a deformed cow
    squid: a slimy squid
    irongolem: a friendly iron golem
````
#### [Back to top](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#configuration)


# Mana Configuration
#### This section details the `mana.yml` file and all the options within it. The default `mana.yml` can be found [here](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/mana.yml).

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| enable-mana-system | Whether to use the native mana system. At more advanced levels of the plugin, you may consider replacing this with a custom variable system. To learn more about variables, check [here](http://magicspells.site.nfoservers.com/forums/discussion/7/tutorial-variables-i-introduction#latest). | true |
| mana-bar-prefix | The prefix to use for the chat-based mana bar. | "Mana:" |
| mana-bar-size | The number of characters to use in chat to represent the mana bar. | 35 |
| color-full | The color to use in the chat mana bar to represent filled mana. Accepts values from 0 to 9, and a to f. | 1 |
| color-empty | The color to use in the chat mana bar to represent empty mana space. Accepts values from 0 to 9, and a to f. | 0 |
| default-max-mana | The maximum amount of mana to give the default user. | 100 |
| default-regen-amount | How much mana to regen per regeneration "tick". | 5 |
| regen-interval | The frequency of mana regeneration. Measured in ticks, where 20 equals 1 second. | 100 |
| show-mana-on-use | Whether to display the mana bar in chat when the player uses it. | false |
| show-mana-on-regen | Whether to display the mana bar in chat when regeneration ticks happen. | false |
| show-mana-on-wood-tool | Attempts to display mana count on a durability bar in the defined tool-slot. | false |
| show-mana-on-hunger-bar | Moves the mana bar to the player's hunger bar. | false |
| show-mana-on-experience-bar | The standard location for mana, moves the mana bar to the player's exp bar. Vanilla exp is not overwritten, only visually changed. Players retain their vanilla exp count even when it displays their mana. | true |
| tool-slot | The slot to place the wooden tool from show-mana-on-wood-tool in the player's inventory. | 8 |
| mana-potion-cooldown | The cooldown on mana potion usage. | 30 |
| str-mana-potion-on-cooldown | The string message for the mana potion cooldown. | You cannot use another mana potion yet (%c seconds). |

The sections not listed above are as follows.
#### Mana Ranks

The magicspells mana system has a functionality called "ranks". These can be assigned via permission, `magicspells.rank.\<rankname\>`. The config section defaults to having 3, but you can make as many as you want, and distribute them however you'd like.
````yaml
ranks:
    master:
        max-mana: 200
        regen-amount: 10
        prefix: "Mana:"
        color-full: 1
        color-empty: 0
    adept:
        max-mana: 150
        regen-amount: 7
        prefix: "Mana:"
        color-full: 1
        color-empty: 0
    novice:
        max-mana: 100
        regen-amount: 5
        prefix: "Mana:"
        color-full: 1
        color-empty: 0
````

#### Mana Potions
The final config section is of mana potion items and associated mana restoration. Each item in the list should be in the format “itemid:data mana”. The data is optional. See the example below. By default, a lapiz item, glowstone dust, and redstone item are set as mana potions. The list uses numerical ID's, however these are not reccomended as they have been deprecated as of 1.13. This section will be changed to reflect that soon. 
````yaml
mana-potions:
    - 351:4 100
    - 348 60
    - 331 30
````

#### [Back to top](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#configuration)

# Spell Configuration
The section covers all base spell options. For individual spell options visit the [spell list](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-List).

#### General Spell Options:

|             Option             	| Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                 	| Variable Type 	| Default Value            	|
|:------------------------------:	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|---------------	|--------------------------	|
| `debug`                        	| Enables spell-specific debug mode.                                                                                                                                                                                                                                                                                                                                                                                                                                          	| Boolean       	| false                    	|
| `name`                         	| String that gets displayed as spell name when scrolling through a spell list. We call it the external spell name because when listing a spell with this option as a subspell, you wouldn't use this name, but the internal spell name. It supports color codes, but when trying to cast the spell using the cast command, you have to specify the spell in quotations, without color codes.                                                                                 	| String        	| null                     	|
| `aliases`                      	| A list of strings that can act as internal spell names. They cannot be used when specifying the spell as a subspell.                                                                                                                                                                                                                                                                                                                                                        	| String List   	| null                     	|
| `helper-spell`                 	| When enabled it changes the way the spell loads in the plugin by disabling some features and hiding the spell from the spell list. The feature should only be used on spells that are casted as subspells, not on spells that cast directly as main spells - spells with `cast-item`, Passive spells, etc. That way only the main spells require permission options, any subspell that the main spells cast with this option enabled will skip further permission checking. 	| Boolean       	| false                    	|
| `always-granted`               	| If enabled, all players will be taught this spell. For more about permissions check [this page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Permissions) of our wiki.                                                                                                                                                                                                                                                                                              	| Boolean       	| false                    	|
| `permission-name`              	| It defaults to the internal spell name, but it can be changed to any string. Multiple spells can have the same `permission-name`. For more about permissions visit [this page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Permissions).                                                                                                                                                                                                                           	| String        	| Internal spell name      	|
| `incantations`                 	| A list of strings that would cast the spell when sent in chat by a player.                                                                                                                                                                                                                                                                                                                                                                                                  	| String list   	| null                     	|
| `description`                  	| A string that would be sent to chat when using the Help spell.                                                                                                                                                                                                                                                                                                                                                                                                              	| String        	| null                     	|
| `cast-item`                    	| Item Type that would make the spell cast whenever it is left-clicked. This option accepts one item or multiple of them seperated by commas.                                                                                                                                                                                                                                                                                                                                 	| String        	| null                     	|
| `cast-items`                   	| Same as above, but defined as a list of strings.                                                                                                                                                                                                                                                                                                                                                                                                                            	| String List   	| null                     	|
| `right-click-cast-item`        	| Item Type that would make the spell cast whenever it is right-clicked. This option accepts one item or multiple of them seperated by commas.                                                                                                                                                                                                                                                                                                                                	| String        	| null                     	|
| `right-click-cast-items`       	| Same as above, but defined as a list of strings.                                                                                                                                                                                                                                                                                                                                                                                                                            	| String List   	| null                     	|
| `consume-cast-item`            	| Item Type that would make the spell cast whenever it is consumed. This option accepts one Item Type or multiple of them seperated by commas. Examples of these items are potions, food, etc.                                                                                                                                                                                                                                                                                	| String        	| null                     	|
| `consume-cast-items`           	| Same as above, but defined as a list of strings.                                                                                                                                                                                                                                                                                                                                                                                                                            	| String List   	| null                     	|
| `dance-cast-sequence`          	| Series of characters that represent actions for the dance casting sequence.                                                                                                                                                                                                                                                                                                                                                                                                 	| String        	| null                     	|
| `require-cast-item-on-command` 	| When true the player must be holding the cast item even when casting with the `/cast` command.                                                                                                                                                                                                                                                                                                                                                                              	| Boolean       	| false                    	|
| `bindable`                     	| Defines wether this spell can be bound on an item. There is a difference between cast item methods and items spells have been bound on.                                                                                                                                                                                                                                                                                                                                     	| Boolean       	| true                     	|
| `bindable-items`               	| A list of items this spell can be bound to using the Bind Spell. Leaving this option undefined makes the spell bindable to all types of items.                                                                                                                                                                                                                                                                                                                              	| String List   	| null                     	|
| `spell-icon`                   	| An item that represents this spell for the Spellicon feature. Format: `item:id|name`.                                                                                                                                                                                                                                                                                                                                                                                       	| String        	| null                     	|
| `broadcast-range`              	| Distance that spell strings are broadcast from the casting player to other players nearby. This option overwrites the default range specified in your `general.yml` file.                                                                                                                                                                                                                                                                                                   	| Integer       	| Defined in `general.yml` 	|
| `experience`                   	| Amount of experience given to the caster upon successful cast.                                                                                                                                                                                                                                                                                                                                                                                                              	| Integer       	| 0                        	|
| `cast-time`                    	| Warm-up time defined in server ticks before the spell casts successfully. Effect position that can be used at start of warm-up time is `startcast`. Leave at 0 for instant cast.                                                                                                                                                                                                                                                                                            	| Integer       	| 0                        	|
| `interrupt-on-move`            	| If `cast-time` is defined above 0, this interrupts the cast-time for the spell when the player moves. The spell then fails to cast.                                                                                                                                                                                                                                                                                                                                         	| Boolean       	| true                     	|
| `interrupt-on-teleport`        	| Same as above, but this listens for any kind of teleport event to cancel the warm-up.                                                                                                                                                                                                                                                                                                                                                                                       	| Boolean       	| true                     	|
| `interrupt-on-damage`          	| Same as above, but this listens for when the caster recieves damage to cancel the warm-up.                                                                                                                                                                                                                                                                                                                                                                                  	| Boolean       	| false                    	|
| `interrupt-on-cast`            	| Same as above, but this listens for whenever a spell is casted to cancel warm-up.                                                                                                                                                                                                                                                                                                                                                                                           	| Boolean       	| true                     	|
| `spell-on-interrupt`           	| Spell to cast if `cast-time` fails for the above mentioned reasons.                                                                                                                                                                                                                                                                                                                                                                                                         	| String        	| null                     	|
| `effects`                      	| Configuration section for Spell Effects.                                                                                                                                                                                                                                                                                                                                                                                                                                    	| Map           	|                          	|
| `cost`                         	| A string list of reagent costs required for the spell to cast. The list includes: `health`, `mana`, `hunger`, `experience`, `levels`, `durability`, `money` (if Valut plugin is present), and Item Type. All items on this list require quantity seperated from the reagent by a space character except Item Type which will assume the quantity of 1 if not specified.                                                                                                     	| String List   	| null                     	|
| `cooldown`                     	| Defines in seconds and it is applied post cast. It can be modified using the `cooldown` modifier action and the [ModifyCooldown spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Modify-Cooldown-Spell). `general.yml` includes an option that defines wether cooldown is reset on plugin reload. It can also be reset using the command `/c resetcd`                                                                                                            	| Integer       	| 0                        	|
| `server-cooldown`              	| Şame as above but the cooldown is applied to everyone on cast.                                                                                                                                                                                                                                                                                                                                                                                                              	| Integer       	| 0                        	|
| `shared-cooldowns`             	| Applies cooldown to the spell and to all spells defined in this spell list.                                                                                                                                                                                                                                                                                                                                                                                                 	| String List   	| null                     	|
| `ignore-global-cooldown`       	| Ignores the cooldown set on `server-cooldown`.                                                                                                                                                                                                                                                                                                                                                                                                                              	| Boolean       	| false                    	|
| `charges`                      	| Defines how many times this spell can be casted before cooldown is applied.                                                                                                                                                                                                                                                                                                                                                                                                 	| Integer       	| 0                        	|
| `recharge-sound`               	| Plays the sound by defined on charges decrement at an constant volume and pitch value of 1.                                                                                                                                                                                                                                                                                                                                                                                 	| String        	| null                     	|
| `modifiers`                    	| View further documentation on [this page](https://github.com/TheComputerGeek2/MagicSpells/wiki/modifiers).                                                                                                                                                                                                                                                                                                                                                                  	| String List   	| null                     	|
| `prerequisites`                	| A list of spells that the caster is required to lready know in order to **learn** this spell.                                                                                                                                                                                                                                                                                                                                                                               	| String List   	| null                     	|
| `replaces`                     	| Define a list of spells that this spell would replace upon when it gets learned by the caster.                                                                                                                                                                                                                                                                                                                                                                              	| String List   	| null                     	|
| `precludes`                    	| A list of spells the player can no longer **learn** if they know this spell.                                                                                                                                                                                                                                                                                                                                                                                                	| String List   	| null                     	|
| `restrict-to-worlds`           	| List of worlds this spell would be restricted to. It would not be castable in any other world.                                                                                                                                                                                                                                                                                                                                                                              	| String List   	| null                     	|
| `variable-mods-cast`           	| Define a list of variable names and value modification methods seperated by a space. The variables are modified even if the spell fails to cast - use the option below instead to avoid that. Operations: `=` (set), `+`, `-`, `/`, `*`, `^` (power). The value after, not seperated by anything, should be the value it gets modified by. Example: `variable-mods-cast: [varName =10]` If operation is not specified, it will assume the operation of `add`.               	| String List   	| null                     	|
| `variable-mods-casted`         	| Same as above but it only modifies the variables on successful cast.                                                                                                                                                                                                                                                                                                                                                                                                        	| String List   	| null                     	|
| `sound-on-cooldown`            	| Plays the sound by defined if the spell is currently on cooldown, at an constant volume and pitch value of 1.                                                                                                                                                                                                                                                                                                                                                               	| String        	| Defined in `general.yml` 	|
| `sound-missing-reagents`       	| Plays the sound by defined if the caster is missing the reagents required, at an constant volume and pitch value of 1.                                                                                                                                                                                                                                                                                                                                                      	| String        	| Defined in `general.yml` 	|

#### Instant Spell Configuration:
#### Targeted Spell Configuration:
#### Buff Spell Configuration:
#### [Back to top](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#configuration)

# Spell Copies
#### [Back to top](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#configuration)

# No Magic Zones
#### [Back to top](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#configuration)
