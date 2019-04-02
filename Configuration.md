# Configuration
Please be aware that this page has not been created fully yet. Be patient, and for now, take a look at the [spell list](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-List) section! Thank you for your support!

#### On this page:

* [General Configuration](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#general-configuration-1)
* [Mana Configuration](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#mana-configuration-1)
* [Spell Configuration](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#spell-configuration-1)
* [Spell Copies](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#spell-copies-1)
* [No Magic Zones](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#no-magic-zones-1)


# General Configuration  
#### This section details the general.yml file and all the options within it. The default general.yml can be found [here](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/general.yml).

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
#### This section details the mana.yml file and all the options within it. The default mana.yml can be found [here](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/mana.yml).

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
#### [Back to top](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#configuration)

# Spell Copies  
#### [Back to top](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#configuration)

# No Magic Zones  
#### [Back to top](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#configuration)
