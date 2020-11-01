# Configuration
Please be aware that this page has not been created fully yet. Be patient, and for now, take a look at the [spell list](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-List) section! Thank you for your support!

#### On this page:

* [General Configuration](#general-configuration)
* [Mana Configuration](#mana-configuration)
* [Spell Configuration](#spell-configuration)
* [No Magic Zones](#no-magic-zones)
* [Entity Data Configuration](#entity-data-configuration)


# General Configuration  
**This section details the [`general.yml`](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/resources/general.yml) file and all the options within it.**.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| debug | Turns on the debug feature. This will print out a lot of extra information in the console when using the plugin. | false |
| debug-level | This determines how much debug information should be printed. This is the scale of 1 to 4, with 1 being only the most basic debug info, and 4 being absolutely everything. | 3 |
| enable-error-logging | This will turn on or off the error logging feature. While on, any errors that occur will generate a file in an errors folder. You may want to turn this off if you run into a spell generating errors at incredibly fast speeds, as it can cause a massive amount of error files to pile up if you don't take care of the issue fast. | true |
| enable-stat-collection | Allows the collection of some information about your server to the magicspells dev's. This information is used purely for review purposes and is preferred to be kept enabled so that we can continue to improve the plugin. | true |
| enable-volatile-features | **Need explanation** | true |
| enable-tab-completion | This is a feature that will allow you to press tab to auto-complete your commands with certain inputs, such as spells from your list. | true |
| str-cast-usage | This is a string message for the basic help command if you improperly use the /cast command. It is recommended you don't change the format of this too much. | Usage: /cast \<spell\>. Use /cast list to see a list of spells. |
| str-unknown-spell | The string message sent if a player attempts to cast a spell they don't know. | You do not know a spell with that name. |
| str-spell-change | The string message sent when a player switches between spells on a bound item. | You are now using the %s spell. |
| str-spell-change-empty | The string message sent when the player switches to no spell at all. Requires allow-cycle-to-no-spell to be set to true. | You are no longer using a spell. |
| str-on-cooldown | The default cooldown message. | That spell is on cooldown (%c seconds remaining). |
| str-missing-reagents | The string message for when a player does not have the right reagents available to cast a spell. | You do not have the required reagents for that spell. |
| str-cant-cast | The string message for if a player is unable to cast a spell for some reason. | You can't cast that spell right now. |
| str-wrong-world | The string message for when a player attempts to cast a spell that is not permitted in that world by the spell's config. | You cannot cast that spell here. | 
| str-console-name | The name to use for the console in any string arguments. | Admin |
| text-color | The default color for magicspells. Accepts numbers 0 through 9, and letters a through f. | 3 |
| broadcast-range | The range in blocks that certain string messages in spells should broadcast, such as str-cast-others. | 20 |
| spell-icon-slot | **Need Explanation** | -1 |
| separate-player-spells-per-world | Whether to create separate spellbooks for a player per world. This would allow you to have different kinds of spell sets per world. | false |
| allow-cycle-to-no-spell | The option to let players cycle to "no spell" on any bound item. | false |
| always-show-message-on-cycle | The option to always show str-spell-change when cycling through spells. | false |
| only-cycle-to-castable-spells | This option determines whether the player will be able to scroll through all spells bound to that item, or only the ones that they know. | true |
| allow-cast-with-fist | This allows players to bind things to their fist. | false |
| cast-with-left-click | This option, if true, will force default casting to be done through left-clicking. | true |
| cast-with-right-click | This option, if true, will force default casting to be done through right-clicking. | false |
| cycle-spells-with-offhand-action | **Need Explanation** | false |
| ops-have-all-spells | Whether to give opped players all the spells in the game. | true |
| ops-ignore-reagents | Whether to let opped players ignore all costs. | true |
| ops-ignore-cooldowns | Whether to let opped players ignore all cooldowns. | true |
| ops-ignore-cast-times | Whether to let opped players ignore all cast times. | true |
| default-all-perms-false | Whether to negate all permissions by default so that you can set which ones you'd like to have given to all players yourself. | false |
| hide-magic-item-tooltips | Whether to hide the tooltips of magic items.| false |
| ignore-default-bindings | Whether to ignore all set cast-item options in spells. | false |
| ignore-cast-item-enchants | If true, cast items will be used regardless of what enchantments are on them. If cast-item is a stick, all sticks will work, even if they have enchantments on them. | true |
| ignore-cast-item-names | Whether to ignore named cast items. If cast-item is a stick, all sticks, regardless of their name, will work. If disabled, you can use colored names to differentiate cast items. | false |
| ignore-cast-item-amount | Whether to ignore the number of cast items.| true |
| ignore-cast-item-name-colors | Whether to ignore the name colors of cast items.| false |
| ignore-cast-item-breakability | Whether to ignore the breakability of cast items.| true |
| ignore-cast-item-color | Whether to ignore the color of cast items.| true |
| ignore-cast-item-potion-types | Whether to ignore the potion types of cast items.| true |
| ignore-cast-item-title | Whether to ignore the book title of cast items.| true |
| ignore-cast-item-author | Whether to ignore the book author of cast items.| true |
| ignore-cast-item-lore | Whether to ignore the lore of cast items.| true |
| ignore-cast-item-custom-model-data| Whether to ignore the custom model data of cast items.| true |
| ignore-cast-item-durability | A list of items to ignore durability on when looking at cast items. | [ ] |
| los-transparent-blocks | A list of blocks that count as "transparent" in line of sight dependent spells, such as targeted spells. It also determines whether beam and particle projectiles (among others) will go through the blocks listed. | [ ] |
| global-cooldown | A length of time, determined in milliseconds, to force players to wait between casting any and all spells. A value of 500 equals half a second. | 500 |
| global-radius| Global radius limit for all spells that support it. | 500 |
| check-world-pvp-flag | Whether to check if PVP is enabled in a world before harming another player. | true |
| cast-on-animate | **Need Explanation** | false |
| use-exp-bar-as-cast-time-bar | Whether to use the exp bar as a cast time bar. When waiting for a cast time to go through, the bar will slowly move from left to right as if being filled with exp. It will revert to its normal state after the spell has been cast. | true |
| cooldowns-persist-through-reload | Whether to force cooldowns to remain as they were through a reload of the plugin. | true |
| allow-anticheat-integrations | If enabled, will allow compatible anti-cheat plugins to hook into magicspells for better usage. | false |
| ignore-grant-perms-fake-value | **Need Explanation** | true |

**The section below is a list of entity-names. They are used in strings to represent names of entities by default.**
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
#### [Back to top](#configuration)


# Mana Configuration
**This section details the `mana.yml` file and all the options within it. The default `mana.yml` can be found [here](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/resources/mana.yml).**

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| enable-mana-system | Whether to use the native mana system. At more advanced levels of the plugin, you may consider replacing this with a custom variable system. To learn more about variables, check [here](http://magicspells.site.nfoservers.com/forums/discussion/7/tutorial-variables-i-introduction#latest). | true |
| default-prefix | The prefix to use for the chat-based mana bar. | "Mana:" |
| default-symbol | The symbol to use for the chat-based mana bar. | '=' |
| default-size | The number of characters to use in chat to represent the mana bar. | 35 |
| default-color-full | The color to use in the chat mana bar to represent filled mana. Accepts values from 0 to 9, and a to f. | 1 |
| default-color-empty | The color to use in the chat mana bar to represent empty mana space. Accepts values from 0 to 9, and a to f. | 0 |
| default-max-mana | The maximum amount of mana to give the default user. | 100 |
| default-starting-mana | The default amount of starting mana to give the default user. | 100 |
| default-regen-amount | How much mana to regen per regeneration "tick". | 5 |
| default-regen-interval | The frequency of mana regeneration. Measured in ticks, where 20 ticks equal 1 second. | 20 |
| show-mana-on-use | Whether to display the mana bar in chat when the player uses it. | false |
| show-mana-on-regen | Whether to display the mana bar in chat when regeneration ticks happen. | false |
| show-mana-on-hunger-bar | Moves the mana bar to the player's hunger bar. | false |
| show-mana-on-action-bar | Moves the mana bar to the player's action bar. | false |
| show-mana-on-experience-bar | The standard location for mana. This moves the mana bar to the player's exp bar. Vanilla exp is not overwritten, only visually changed. Players retain their vanilla exp count even when it displays their mana. | true |


The sections not listed above are as follows.
### Mana Ranks:

The magicspells mana system has a functionality called "ranks". These can be assigned via permission, `magicspells.rank.(rank)`. The config section defaults to having 3, but you can make as many as you want, and distribute them however you'd like.
````yaml
ranks:
    master:
        prefix: "Mana:"
        symbol: '='
        size: 35
        max-mana: 200
        starting-mana: 200
        regen-amount: 10
        regen-interval: 20
        color-full: 1
        color-empty: 0
    adept:
        prefix: "Mana:"
        symbol: '='
        size: 35
        max-mana: 150
        starting-mana: 150
        regen-amount: 7
        regen-interval: 20
        color-full: 1
        color-empty: 0
    novice:
        prefix: "Mana:"
        symbol: '='
        size: 35
        max-mana: 100
        starting-mana: 100
        regen-amount: 5
        regen-interval: 20
        color-full: 1
        color-empty: 0
````


#### [Back to top](#configuration)

# Spell Configuration
* The section covers all base spell options. For individual spell options visit the [spell list](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-List).
* Spell can be placed in any file which starts with "spell" and ends with ".yml" (a YAML configuration file).
* Spell files can be placed in the root folder or any folder in root starting with "spells". This does not support subfolders of spell folders.
* Click on the following to jump to the right section:
    * [**General Spell Options**](#general-spell-options)
    * [**Instant spell configuration options**](#instant-spell-configuration)
    * [**Targeted spell configuration options**](#targeted-spell-configuration)
    * [**Buff spell configuration options**](#buff-spell-configuration).
* [**Click Here**](http://magicspells.site.nfoservers.com/forums/discussion/30/cast-arguments-modes-delays-power#latest) for a guide about Subspell arguments.

#### General Spell Options:
|           **Option**           |                                                                                                                                                                                                                               **Description**                                                                                                                                                                                                                               |   **Variable Type**   |     **Default Value**    |
|:------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:---------------------:|:------------------------:|
|             `debug`            | Enables spell-specific debug mode.                                                                                                                                                                                                                                                                                                                                                                                                                                          |        Boolean        |           false          |
|             `name`             | String that gets displayed as spell name when scrolling through a spell list. We call it the external spell name because when listing a spell with this option as a subspell, you wouldn't use this name, but the internal spell name. It supports color codes, but when trying to cast the spell using the cast command, you have to specify the spell in quotations, without color codes.                                                                                 |         String        |           null           |
|            `aliases`           | A list of strings that can act as internal spell names. They cannot be used when specifying the spell as a subspell.                                                                                                                                                                                                                                                                                                                                                        |      String List      |           null           |
|         `helper-spell`         | When enabled it changes the way the spell loads in the plugin by disabling some features and hiding the spell from the spell list. The feature should only be used on spells that are casted as subspells, not on spells that cast directly as main spells - spells with `cast-item`, Passive spells, etc. That way only the main spells require permission options, any subspell that the main spells cast with this option enabled will skip further permission checking. |        Boolean        |           false          |
|        `always-granted`        | If enabled, all players will be taught this spell. For more about permissions check [this page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Permissions) of our wiki.                                                                                                                                                                                                                                                                                              |        Boolean        |           false          |
|        `permission-name`       | It defaults to the internal spell name, but it can be changed to any string. Multiple spells can have the same `permission-name`. For more about permissions visit [this page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Permissions).                                                                                                                                                                                                                           |         String        |    Internal spell name   |
|         `incantations`         | A list of strings that would cast the spell when sent in chat by a player.                                                                                                                                                                                                                                                                                                                                                                                                  |      String list      |           null           |
|          `description`         | A string that would be sent to chat when using the Help spell.                                                                                                                                                                                                                                                                                                                                                                                                              |         String        |           null           |
|           `cast-item`          | Item Type that would make the spell cast whenever it is left-clicked. This option accepts one item or multiple of them separated by commas. Learn more about cast items [`here`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-Items)                                                                                                                                                                                                                                                                                                                                |         String        |           null           |
|          `cast-items`          | Same as above, but each Item Type is defined as an element of the string list.                                                                                                                                                                                                                                                                                                                                                                                              |      String List      |           null           |
|     `right-click-cast-item`    | Item Type that would make the spell cast whenever it is right-clicked. This option accepts one item or multiple of them separated by commas.                                                                                                                                                                                                                                                                                                                                |         String        |           null           |
|    `right-click-cast-items`    | Same as above, but each Item Type is defined as an element of the string list.                                                                                                                                                                                                                                                                                                                                                                                              |      String List      |           null           |
|       `consume-cast-item`      | Item Type that would make the spell cast whenever it is consumed. This option accepts one Item Type or multiple of them separated by commas. Examples of these items are potions, food, etc.                                                                                                                                                                                                                                                                                |         String        |           null           |
|      `consume-cast-items`      | Same as above, but defined as a list of strings.                                                                                                                                                                                                                                                                                                                                                                                                                            |      String List      |           null           |
|     `cast-with-left-click`     | Defines whether the spell is castable on left click with the cast item thereof or on the bound item.                                                                                                                                                                                                                                                                                                                                                                        |        Boolean        | Defined in `general.yml` |
|     `cast-with-right-click`    | Defines whether the spell is castable on right-click with the cast item thereof.                                                                                                                                                                                                                                                                                                                                                                                            |        Boolean        | Defined in `general.yml` |
|      `dance-cast-sequence`     | Series of characters that represent actions for the dance casting sequence.                                                                                                                                                                                                                                                                                                                                                                                                 |         String        |           null           |
| `require-cast-item-on-command` | When true the player must be holding the cast item even when casting with the `/cast` command.                                                                                                                                                                                                                                                                                                                                                                              |        Boolean        |           false          |
|           `bindable`           | Defines whether this spell can be bound on an item. There is a difference between cast item methods and items spells have been bound on.                                                                                                                                                                                                                                                                                                                                     |        Boolean        |           true           |
|        `bindable-items`        | A list of items this spell can be bound to using the Bind Spell. Leaving this option undefined makes the spell bindable to all types of items.                                                                                                                                                                                                                                                                                                                              |      String List      |           null           |
|          `spell-icon`          | An item that represents this spell for the Spellicon feature. Format: `item:data\                                                                                                                                                                                                                                                                                                                                                                                           |         name`.        |          String          |
|        `broadcast-range`       | Distance that spell strings are broadcast from the casting player to other players nearby. This option overwrites the default range specified in your `general.yml` file.                                                                                                                                                                                                                                                                                                   |        Integer        | Defined in `general.yml` |
|          `experience`          | Amount of experience given to the caster upon successful cast.                                                                                                                                                                                                                                                                                                                                                                                                              |        Integer        |             0            |
|           `cast-time`          | Warm-up time defined in server ticks before the spell casts successfully. Effect position that can be used at the start of warm-up time is `startcast`. Leave at 0 for an instant cast.                                                                                                                                                                                                                                                                                            |        Integer        |             0            |
|       `interrupt-on-move`      | If `cast-time` is defined above 0, this interrupts the cast-time for the spell when the player moves. The spell then fails to cast.                                                                                                                                                                                                                                                                                                                                         |        Boolean        |           true           |
|     `interrupt-on-teleport`    | Same as above, but this listens for any kind of teleport event to cancel the warm-up.                                                                                                                                                                                                                                                                                                                                                                                       |        Boolean        |           true           |
|      `interrupt-on-damage`     | Same as above, but this listens for when the caster receives damage to cancel the warm-up.                                                                                                                                                                                                                                                                                                                                                                                  |        Boolean        |           false          |
|       `interrupt-on-cast`      | Same as above, but this listens for whenever a spell is casted to cancel warm-up.                                                                                                                                                                                                                                                                                                                                                                                           |        Boolean        |           true           |
|      `spell-on-interrupt`      | Spell to cast if `cast-time` fails for the above mentioned reasons.                                                                                                                                                                                                                                                                                                                                                                                                         |         String        |           null           |
|           `min-range`          | Minimal range required for the targeting handler defined in block distance.                                                                                                                                                                                                                                                                                                                                                                                                 |        Integer        |             0            |
|             `range`            | Same as above but it defines the maximal range.                                                                                                                                                                                                                                                                                                                                                                                                                                 |        Integer        |            20            |
|   `spell-power-affects-range`  | Defines if the range is affected by Spell Power.                                                                                                                                                                                                                                                                                                                                                                                                                                |        Boolean        |           false          |
|           `obey-los`           | Defines whether the target handler should obey caster's line of sight.                                                                                                                                                                                                                                                                                                                                                                                                      |        Boolean        |           true           |
|          `can-target`          | Restrict the target handler with a valid target list either as a string list or a string with the items separated by a comma. Valid targets: `self` or `caster`, `player` or `players`, `invisible` or `invisibles`, `nonplayer` or `nonplayers`, `monster` or `monsters`, `animal` or `animals`, [entity type (this link may include entities from versions above yours)](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Entity.html).                  | String List or String |           null           |
|        `target-players`        | Defines if the target handler should target players.                                                                                                                                                                                                                                                                                                                                                                                                                        |        Boolean        |           true           |
|      `target-non-players`      | Same as above for entities that aren't players.                                                                                                                                                                                                                                                                                                                                                                                                                             |        Boolean        |           true           |
|          `beneficial`          | Marks this spell as "beneficial". This modifies how targets are chosen by the target handler when using MagicSpellsTeams or other add-ons.                                                                                                                                                                                                                                                                                                                                   |        Boolean        |   Varies (Have no clue)  |
|      `target-damage-cause`     | Damage type string for fake damage cause that wouldn't actually be applied to the target. This option and the one below only exists to create a fake damage event for compatibility for other plugins.                                                                                                                                                                                                                                                                      |         String        |           null           |
|     `target-damage-amount`     | The amount of fake damage to apply. See option above for more info.                                                                                                                                                                                                                                                                                                                                                                                                         |        Integer        |             0            |
|            `effects`           | Configuration section for [Spell Effects](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Effects).                                                                                                                                                                                                                                                                                                                                                              |          Map          |                          |
|             `cost`             | A string list of reagent costs required for the spell to cast. The list includes: `health`, `mana`, `hunger`, `experience`, `levels`, `variable` (`- variable <variableName> <amount>`), `durability`, `money` (if Vault plugin is present), and Item Type. All items on this list require quantity separated from the reagent by a space character except Item Type which will assume the quantity of 1 if not specified.                                                                                                     |      String List      |           null           |
|           `cooldown`           | Defines in seconds and it is applied post cast. It can be modified using the `cooldown` modifier action and the [ModifyCooldown spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Modify-Cooldown-Spell). `general.yml` includes an option that defines whether cooldown is reset on plugin reload. It can also be reset using the command `/c resetcd`                                                                                                            |         Float         |             0            |
|        `server-cooldown`       | Same as above but the cooldown is applied to everyone on cast.                                                                                                                                                                                                                                                                                                                                                                                                              |         Float         |             0            |
|       `shared-cooldowns`       | Applies cooldown to the spell and to all spells defined in this spell list.                                                                                                                                                                                                                                                                                                                                                                                                 |      String List      |           null           |
|    `ignore-global-cooldown`    | Ignores the cooldown set on `server-cooldown`.                                                                                                                                                                                                                                                                                                                                                                                                                              |        Boolean        |           false          |
|            `charges`           | Defines how many times this spell can be casted before the cooldown is applied.                                                                                                                                                                                                                                                                                                                                                                                                 |        Integer        |             0            |
|        `recharge-sound`        | Plays the sound by defined on charges decrement at a constant volume and pitch value of 1.                                                                                                                                                                                                                                                                                                                                                                                 |         String        |           null           |
|           `modifiers`          | View further documentation on [this page](https://github.com/TheComputerGeek2/MagicSpells/wiki/modifiers).                                                                                                                                                                                                                                                                                                                                                                  |      String List      |           null           |
|       `target-modifiers`       | Conditions for the target to consider for the target handler. View further documentation on [this page](https://github.com/TheComputerGeek2/MagicSpells/wiki/modifiers).          
|      String List      |           null           |
|       `location-modifiers`       | Conditions for the target location to consider for the target handler. View further documentation on [this page](https://github.com/TheComputerGeek2/MagicSpells/wiki/modifiers).                                                                                                                                                                                                                                                                                            |      String List      |           null           |
|         `prerequisites`        | A list of spells that the caster is required to already know in order to **learn** this spell.                                                                                                                                                                                                                                                                                                                                                                               |      String List      |           null           |
|           `replaces`           | Define a list of spells that this spell would replace upon when it gets learned by the caster.                                                                                                                                                                                                                                                                                                                                                                              |      String List      |           null           |
|           `precludes`          | A list of spells the player can no longer **learn** if they know this spell.                                                                                                                                                                                                                                                                                                                                                                                                |      String List      |           null           |
|      `restrict-to-worlds`      | List of worlds this spell would be restricted to. It would not be castable in any other world.                                                                                                                                                                                                                                                                                                                                                                              |      String List      |           null           |
|      `variable-mods-cast`      | Define a list of variable names and value modification methods separated by a space. The variables are modified even if the spell fails to cast - use the option below instead to avoid that. Operations: `=` (set), `+`, `-`, `/`, `*`, `^` (power), `%` (modulo), `?` (randomiser, bounds from 0 to the argument). The value after, not separated by anything, should be the value it gets modified by. Example: `variable-mods-cast: [varName =10]` If operation is not specified, it will assume the operation of `add`.               |      String List      |           null           |
|     `variable-mods-casted`     | Same as above but it only modifies the caster's variable values on the successful cast.                                                                                                                                                                                                                                                                                                                                                                                         |      String List      |           null           |
|     `variable-mods-target`     | Same as above but it modifies the target's variable values if the targeted spell successfully found a target.                                                                                                                                                                                                                                                                                                                                                                |      String List      |           null           |
|       `sound-on-cooldown`      | Plays the sound by defined if the spell is currently on cooldown, at a constant volume and pitch value of 1.                                                                                                                                                                                                                                                                                                                                                               |         String        | Defined in `general.yml` |
|    `sound-missing-reagents`    | Plays the sound by defined if the caster is missing the reagents required, at a constant volume and pitch value of 1.                                                                                                                                                                                                                                                                                                                                                      |         String        | Defined in `general.yml` |
|           `str-cost`           | String that gets displayed under Cost on the Help spell.                                                                                                                                                                                                                                                                                                                                                                                                                    |         String        |           null           |
|         `str-cast-self`        | String sent to the caster on the successful cast.                                                                                                                                                                                                                                                                                                                                                                                                                              |         String        |           null           |
|        `str-cast-others`       | String sent to the other players nearby. The range is defined by the `broadcast-range` option which, if not defined, will assume the value specified in `general.yml` instead.                                                                                                                                                                                                                                                                                              |         String        |           null           |
|        `str-on-cooldown`       | String sent to the caster if the spell is currently on cooldown.                                                                                                                                                                                                                                                                                                                                                                                                            |         String        | Defined in `general.yml` |
|     `str-missing-reagents`     | String sent to the caster if the caster does not have the reagents required for the spell to cast successfully.                                                                                                                                                                                                                                                                                                                                                             |         String        | Defined in `general.yml` |
|         `str-cant-cast`        | String sent to the caster if the spell cannot be casted (e.g. if no target is found, etc.)                                                                                                                                                                                                                                                                                                                                                                           |         String        | Defined in `general.yml` |
|         `str-cant-bind`        | String sent to the caster if the spell is not bindable (e.g. if `bindable` is defined as false)                                                                                                                                                                                                                                                                                                                                                                             |         String        |           null           |
|        `str-wrong-world`       | String sent to the caster if the world the caster is in is not defined in `restrict-to-worlds`.                                                                                                                                                                                                                                                                                                                                                                             |         String        | Defined in `general.yml` |
|      `str-wrong-cast-item`     | String sent to the caster if `require-cast-item-on-command` is set to true and they are not holding the cast item.                                                                                                                                                                                                                                                                                                                                                          |         String        | Value of `str-cant-cast` |
|        `str-cast-start`        | String sent to the caster on the successful cast.                                                                                                                                                                                                                                                                                                                                                                                                                              |         String        |           null           |
|        `str-interrupted`       | String sent to the caster if `cast-time` has been interrupted.                                                                                                                                                                                                                                                                                                                                                                                                              |         String        |           null           |
|      `str-modifier-failed`     | String sent to the caster when but a modifier that was specified failed.                                                                                                                                                                                                                                                                                                                                                                                                    |         String        |           null           |
|             `tags`             | Define a list of strings. Some spells support the feature of spell filters that utilize this feature. E.g. `allowed-spell-tags` on the [Silence spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Silence-Spell).                                                                                                                                                                                                                                                 |      String List      |           null           |
#### [Back to top](#configuration)

#### Instant Spell Configuration:
|         **Option**        |                             **Description**                             | **Variable Type** | **Default Value** |
|:---------------------:|:-------------------------------------------------------------------:|:-------------:|:-------------:|
|  `can-cast-with-item` | Defines if this spell is castable with items.                       |    Boolean    |      true     |
| `can-cast-by-command` | Defines if this spell is castable with the `/cast (spell)` command. |    Boolean    |      true     |
#### [Back to top](#configuration)

### Targeted Spell Configuration:
|        **Option**       |                                                         **Description**                                                        | **Variable Type** | **Default Value** |
|:-------------------:|:--------------------------------------------------------------------------------------------------------------------------:|:-------------:|:-------------:|
|  `always-activate`  | Defines if the spell's reagents will be charged and the cooldown activated even if the spell fails to find a valid target. |    Boolean    |     false     |
| `play-fizzle-sound` | Defines if the spell should play the fire extinguish sound if the spell fails to find a valid target.                      |    Boolean    |     false     |
|    `target-self`    | Forces the targeting handler to target the caster instead.                                                                 |    Boolean    |     false     |
|   `spell-on-fail`   | Spell to cast if the spell fails to cast (e.g. if it fails to find a target).                                              |     String    |      null     |
|  `str-cast-target`  | String to send to the target if the target is a player.                                                                    |     String    |      null     |
|   `str-no-target`   | String to send to the caster if the target handler failed to find a valid target.                                          |     String    |      null     |
#### [Back to top](#configuration)

### Buff Spell Configuration:
|        **Option**        |                                                                                                                                                                                                                            **Description**                                                                                                                                                                                                                           | **Variable Type** | **Default Value** |
|:------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------:|:-----------------:|
|   `can-cast-with-item`   | Defines if this spell is castable with items.                                                                                                                                                                                                                                                                                                                                                                                                                        |      Boolean      |        true       |
|   `can-cast-by-command`  | Defines if this spell is castable with the `/cast (spell)` command.                                                                                                                                                                                                                                                                                                                                                                                                  |      Boolean      |        true       |
|        `targeted`        | Defines if this spell should become a targeted spell (it will accept [Targeted Spell Configuration](#targeted-spell-configuration) options). For versions below **MS 4.0** this option will not be able to target entities other than players.                                                                                                                                                                                                                       |      Boolean      |       false       |
|         `toggle`         | Defines whether the spell can be deactivated while it's still active. It will only apply cooldown when its duration fades.                                                                                                                                                                                                                                                                                                                                           |      Boolean      |        true       |
|        `use-cost`        | A string list of reagent costs required for the buff to be active. The cost will be charged on the interval defined with the option below. The list of cost reagents includes: `health`, `mana`, `hunger`, `experience`, `levels`, `durability`, `money` (if Vault plugin is present), and Item Type. All items on this list require quantity separated from the reagent by a space character except Item Type which will assume the quantity of 1 if not specified. |    String List    |        null       |
|    `use-cost-interval`   | Interval defined in ticks for the `use-cost` option.                                                                                                                                                                                                                                                                                                                                                                                                                 |      Integer      |         0         |
|        `num-uses`        | Number of uses before the buff spell expires.                                                                                                                                                                                                                                                                                                                                                                                                                        |      Integer      |         0         |
|        `duration`        | Buff spell duration specified in seconds before the buff expires. Set to 0 do define an infinite duration.                                                                                                                                                                                                                                                                                                                                                              |       Float       |         0         |
| `power-affects-duration` | Defines whether Spell Power can affect the duration of the spell.                                                                                                                                                                                                                                                                                                                                                                                                    |      Boolean      |        true       |
|  `cancel-on-give-damage` | Defines whether the buff spell will cancel if the caster deals damage to another entity.                                                                                                                                                                                                                                                                                                                                                                             |      Boolean      |       false       |
|  `cancel-on-take-damage` | Defines whether the buff spell will cancel if the caster receives damage.                                                                                                                                                                                                                                                                                                                                                                                            |      Boolean      |       false       |
|     `cancel-on-death`    | Defines whether the buff spell will cancel if the caster dies.                                                                                                                                                                                                                                                                                                                                                                                                       |      Boolean      |       false       |
|   `cancel-on-teleport`   | Defines whether the buff spell will cancel if the server emits a teleport event for the caster.                                                                                                                                                                                                                                                                                                                                                                      |      Boolean      |       false       |
| `cancel-on-change-world` | Defines whether the buff spell will cancel if the caster switches worlds.                                                                                                                                                                                                                                                                                                                                                                                            |      Boolean      |       false       |
|  `cancel-on-spell-cast`  | Defines whether the buff spell will cancel if the caster casts a spell.                                                                                                                                                                                                                                                                                                                                                                                              |      Boolean      |       false       |
|    `cancel-on-logout`    | Defines whether the buff spell will cancel if the caster leaves the game.                                                                                                                                                                                                                                                                                                                                                                                            |      Boolean      |       false       |
| `spell-on-use-increment` | Spell that will be casted whenever the buff spell has been used. This spell will be casted once even if `num-uses` is set to 0.                                                                                                                                                                                                                                                                                                                                      |       String      |        null       |
|      `spell-on-cost`     | Spell that will be casted whenever the buff spell tries to charge cost.                                                                                                                                                                                                                                                                                                                                                                                              |       String      |        null       |

#### [Back to top](#configuration)



# No Magic Zones
**No Magic Zones** are defined in `zones.yml`. The region can be defined by two points of a cuboid region. To date, other region types from that are supported are from these plugins: [**WorldGuard**](https://dev.bukkit.org/projects/worldguard) and [**Residence**](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-14.11480/).

### Zone Configuration:
|      **Option**     |                                                                                        **Description**                                                                                       | **Variable Type** |       **Default Value**       |
|:-------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------:|:-----------------------------:|
|      `enabled`      | Defines if this zone should be loaded by the plugin.                                                                                                                                         |      Boolean      |              true             |
|        `type`       | Valid zone types: [`cuboid`](#cuboid), [`worldguard`](#world-guard) or [`residence`](#residence). Check the further configuration of specific zones types by clicking on the specific zone type. |       String      |              null             |
|      `priority`     | The priority of the zone is considered when multiple zones are overlapping. Scroll below for more info about [Zone Processing](#zone-processing).                                            |      Integer      |               0               |
|      `message`      | String sent to the caster if the spell failed due to the caster being in this zone.                                                                                                          |       String      | "You are in a no-magic zone." |
|   `allowed-spells`  | String list of internal spell names. These will be spells that will be allowed in this zone. Scroll below for more info about [Zone Processing](#zone-processing).                           |    String List    |              null             |
| `disallowed-spells` | String list of internal spell names. These will be spells that won't be allowed in this zone. Scroll below for more info about [Zone Processing](#zone-processing).                          |    String List    |              null             |
|     `allow-all`     | Defines whether all spells should be allowed in the zone. Scroll below for more info about [Zone Processing](#zone-processing).                                                              |      Boolean      |             false             |
|    `disallow-all`   | Defines whether all spells should be disallowed in the zone. Scroll below for more info about [Zone Processing](#zone-processing).                                                           |      Boolean      |             true             |

### Zone Type-Specific Configuration:
#### Cuboid:
|  Option  |                                            Description                                            | Variable Type | Default Value |
|:--------:|:-------------------------------------------------------------------------------------------------:|:-------------:|:-------------:|
|  `world` | Defines the world location of the zone.                                                               |     String    |      null     |
| `point1` | Defines the first corner of the cuboid. This is a string in the format "x,y,z" (e.g. `10,100,0`). |     String    |      null     |
| `point2` | Same as above but for the second corner.                                                          |     String    |      null     |

#### World Guard:
|  Option  |                          Description                         | Variable Type | Default Value |
|:--------:|:------------------------------------------------------------:|:-------------:|:-------------:|
|  `world` | Defines the world location of the zone.                          |     String    |      null     |
| `region` | Define the WorldGuard region name to use the cuboid location of. |     String    |      null     |

#### Residence:
|  Option  |                          Description                         | Variable Type | Default Value |
|:--------:|:------------------------------------------------------------:|:-------------:|:-------------:|
| `region` | Define the Residence region name to use the cuboid location of.  |     String    |      null     |

### Zone Processing:
When a spell is cast the no magic zones are processed in the order based on defined `priority`. Higher priority means the zone will be processed first. When a zone is processed, it performs the following checks:
- If `disallowed-spells` is defined and the spell is in that list, then the spell will be disallowed and zone processing will stop.
- If `allowed-spells` is defined and the spell is in that list, then the spell will be allowed and zone processing will stop.
- If `disallow-all` is true and `disallowed-spells` is not set, then the spell will be disallowed and zone processing will stop.
- If `allow-all` is true and `allowed-spells` is not set), then the spell will be allowed and zone processing will stop.
- If none of the above checks succeeds, then zone processing will continue to the next zone.
- If there are no more zones to check, then the spell will be allowed.

#### [Back to top](#configuration)

# Entity Data Configuration
**This section explains how to properly configure entity data section in spells**

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| size | Sets the size of the entity (slime and pufferfish size) | 0 |
| baby | Spawns baby version of the entity | false |
| tamed | Spawns tamed version of the entity | false |
| angry | Spawns angry version of the entity | false |
| chested | Spawns chested version of the entity | false |
| powered  | Spawns powered version of the entity | false |
| saddled | Spawns saddled version of the entity | false |
| sheared | Spawns sheared version of the entity | false |
| material | Defines the material. | "" |
| type | Defines entity type. | "" |
| color | Defines the entity color. | "" |
| pattern-color | Defines the pattern color. | "" |
| style | Defines the entity style | "" |
| entity | Defines the entity type | ""  |

**Supported entities and how options affect them:**

| Entity | Options |  
| ------------- | ------------- |
| player | - |
| wither_skeleton | - |
| zombie_villager | - |
| creeper | powered - makes the creeper powered |
| villager | type - sets the villager profession |
| sheep | color - sets the sheep color <br> sheared - makes the sheep sheared |
| rabbit | type - sets the rabbit type |
| wolf | color - sets the wolf's collar color <br> tamed - makes the wolf tamed <br> angry - makes the wolf angry |
| pig | saddled - makes the pig saddled |
| iron_golem | - |
| mooshroom | - |
| magma_cube | size - sets the magma cube size |
| ocelot | - |
| snow_golem | - |
| wither | - |
| ender_dragon | - |
| horse | color - sets the horse color <br> style - sets the horse style <br> saddled - makes the horse wear a saddle |
| skeleton_horse | saddled - makes the horse wear a saddle |
| zombie_horse | saddled - makes the horse wear a saddle |
| mule | chested - makes the mule wear chests |
| donkey | chested - makes the mule wear chests |
| elder_guardian | - |
| slime | size - sets the slime size |
| cod | - |
| salmon | - |
| pufferfish | size - sets the pufferfish size |
| tropical_fish | type - sets the fish pattern <br> color - sets the fish base color <br> pattern-color - sets the pattern color |
| llama | color - sets the llama color <br> material - sets the decor material |
| polar_bear | - |
| armor_stand | small - makes the armor stand small <br> has-arms - should the armor stand have arms? <br> marker - should it be a marker? (meaning it has a very small collision box) <br> visible - should the armor stand be visible? <br> has-base-plate - should the armor stand have its base plate? <br> head-angle - head angle <br> body-angle - body angle <br> left-arm-angle - left arm angle <br> right-arm-angle - right arm angle <br> left-leg-angle - left leg angle <br> right-leg-angle - right leg angle |
| bat | - |
| blaze | - |
| dolphin | - |
| enderman | material - sets the item in its hands |
| ghast | - |
| guardian | - |
| illusioner | - |
| vindicator | - |
| evoker | - |
| skeleton | - |
| spider | - |
| cave_spider | - |
| giant | - |
| zombie | baby - makes the zombie a baby |
| zombie_pigman  | - |
| silverfish | - |
| witch | - |
| endermite | - |
| shulker | - |
| cow | - |
| chicken  | - |
| squid | - |
| parrot | type - sets the parrot variant |
| turtle | - |
| phantom | size - sets the size of the phantom |
| drowned | - |
| falling_block | material - sets the falling block material |
| item | material - sets the item material |


