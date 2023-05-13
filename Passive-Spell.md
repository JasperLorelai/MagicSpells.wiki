# **PassiveSpell**

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/PassiveSpell.java)

### Description:
Passive spells are different from the rest of the spells in a way that they cannot be casted by the cast command, by cast items (clicking) or as subspells (by another spell like the Multi spell). Instead, Passive spells are considered as main spells, and they are only cast successfully when the listener listed in `triggers` happens. Only then will the Passive spell process its subspells listed in `spells`.

Based on the trigger specified the subspells casted are able to target entities that have caused them. For instance, a `takedamage` trigger fires whenever the caster is attacked. Attaching a pain spell with this trigger will hurt the attacker.

### Configuration Options:
| Option | Description | Default Value |
|---|---|---|
| `chance` | The likelihood that the passive spell will cast its subspells. | 100 |
| `delay` | The amount of time in ticks the passive spell will wait before casting spells. | -1 |
| `can-trigger` | List of valid entity types that can trigger the passive spell. It can be either a string list or a string with the items separated by a comma. Valid types: `self` or `caster`, `player` or `players`, `invisible` or `invisibles`, `nonplayer` or `nonplayers`, `monster` or `monsters`, `animal` or `animals`, [entity type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Entity.html). | players |
| `ignore-cancelled` | Even if the trigger was cancelled, for instance through other plugins, the passive spell's sub-spells will still be cast when enabled. | true |
| `cast-without-target` | Permits the passive spell to cast targeted spells even when a target isn't available. | false |
| `send-failure-messages` | If the casting failed, a message along with a reason will be sent to the caster. | false |
| `cancel-default-action` | Cancel the event that activated this passive spell. For example, cancelling a takedamage trigger would negate the damage. | false |
| `require-cancelled-event` | If enabled the trigger must be cancelled for the passive spell to cast its subspells. | false |
| `cancel-default-action-when-cast-fails` | Cancels the event even if the passive spell failed. | false |
| `triggers` | A list of triggers that the passive spell will attach itself to. | Empty |
| `spells` | A list of spells to cast, in order. **DELAY** cannot be specified like in the [MultiSpell](https://github.com/TheComputerGeek2/MagicSpells/wiki/MultiSpell), but you can use [cast arguments](https://forum.magicspells.dev/index.php?p=/discussion/30/cast-arguments-modes-delays-power). | Empty |

### Triggers:
**TriggerVar** references the string after the listener is separated by a space. Some listeners have extra data which can be configured there (e.g. `ticks 1`).
```yml
triggers:
    - ListenerName TriggerVar
    # No trigger var:
    - startsneak
    # With:
    - ticks 1
```

| Listener Name | Description | Cancellable |
|---|---|---|
| `anvil` | Fires whenever a player puts an item in a slot of an anvil and attempts to repair it. **TriggerVar** format: `(first) (second) (result)` where arguments can be `any` or a [magic item](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `blockbreak` | Fires whenever a player breaks a block. **TriggerVar** can be a comma-separated list of block [materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). | True |
| `blockplace` | Fires whenever a player places a block. **TriggerVar** can be a comma-separated list of block [materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). | True |
| `buff` | Ensures the buff spells specified in `spells` are always active. | False |
| `craft` | Fires whenever a player crafts an item. **TriggerVar** can be a pipe-separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `death` | Fires whenever an entity dies. | False |
| `dismount` | Fires whenever the caster dismounts from an entity. | True |
| `dropitem` | Fires whenever a player drops an item. **TriggerVar** can be a pipe-separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `enchant` | Fires whenever a player enchants an item. **TriggerVar** can be a pipe-separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `entitytarget` | Fires when an entity targets another entity. Has the format `entitytarget <targetReasons>`, where `<targetReasons>` is a pipe separated list of [target reasons](https://papermc.io/javadocs/paper/1.18/org/bukkit/event/entity/EntityTargetEvent.TargetReason.html). | True |
| `enterbed` | Fires whenever a player enters a bed. | True |
| `equip/unequip` | Fires whenever a player equips or unequips are their own armor. **TriggerVar** can be a pipe-separated list of armor-based [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | False |
| `fataldamage` | Fires whenever an entity is dealt fatal damage. | True |
| `fish` | Fires whenever a player is fishing. **TriggerVar** can be a comma separated list of [fishing states](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerFishEvent.State.html) or [entity types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). | True |
| `foodlevelchange` | Fires whenever a player's food level changes. **TriggerVar** can be a pipe-separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `gamemodechange` | Fires whenever a player's game mode changes. **TriggerVar** can be a comma-separated list of [game modes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/GameMode.html). | True |
| `givedamage` | Fires whenever an entity deals damage to another entity. **TriggerVar** can be a pipe separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items) and [damage causes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html). | True |
| `grindstone` | Fires whenever a player puts an item in a grindstone slot. **TriggerVar** format: `(upper) (lower) (result)` where arguments can be `any` or a [magic item](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `hitarrow` | Fires whenever an entity hits an arrow shot on another entity. **TriggerVar** can be a pipe-separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `hotbardeselect` | Fires whenever a player deselects an item on their hotbar. **TriggerVar** can be a pipe separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items)). | True |
| `hotbarselect` | Fires whenever a player selects an item on their hotbar. **TriggerVar** can be a pipe separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items)). | True |
| `inventoryaction` | Fires whenever a player opens or closes an inventory (excluding opening the player inventory). **TriggerVar** can be a comma-separated list of `OPEN` or `CLOSE`. Only the opening action can be cancelled. | True |
| `inventoryclick` | Fires whenever a player performs an inventory action. **TriggerVar** has the format of `<inventory action> <magic item> <magic item>`. `<inventory action>` can either be `null` (all inventory actions) or an action as listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/inventory/InventoryAction.html). The first [magic item](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items) filters the item in the clicked inventory slot (if any), and the second filters the item on the player's cursor (if any). Use `null` in either case to match any item. | True |
| `inventoryclose` | Fires whenever a player closes an inventory. **TriggerVar** can be a comma-separated list of valid inventory names. | False |
| `inventoryopen` | Fires whenever a player opens an inventory (excluding the player's inventory). **TriggerVar** can be a comma-separated list of valid inventory names. | True |
| `join` | Fires whenever a player logs in to the server. | False |
| `jump` | Fires whenever an entity jumps. Cancelling the jump causes the entity to be teleported back to the location it jumped from. Teleport is not visible to players, but if the event is triggered by a player, it will be visible to the jumping player. | True |
| `kill` | Fires whenever a player kills an entity. **TriggerVar** can be a comma-separated list of entity types that can activate this passive trigger (should instead the use option `can-trigger`). | True |
| `leavebed` | Fires whenever a player leaves a bed. | True |
| `leftclickblockcoord` | Fires whenever a player left-clicks a block at a specified location. **TriggerVar** accepts a semicolon-separated list of locations to listen to, with the format  `worldname,x,y,z`. | True |
| `leftclickblocktype` | Fires whenever a player left-clicks a block. **TriggerVar** can be a comma-separated list of block [materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). | True |
| `leftclickitem` | Fires whenever a player left clicks. **TriggerVar** can be a pipe-separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `magicspellsloaded` | Fires whenever the plugin finishes loading. | False |
| `manachange` | Fires whenever a player's mana changes. **TriggerVar** can be a comma-separated list of [mana change reasons](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/mana/ManaChangeReason.java) | True |
| `missarrow` | Fires whenever an entity misses an arrow shot. **TriggerVar** can be a pipe-separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | False |
| `mount` | Fires whenever the caster mounts an entity. | True |
| `offhandswap` | Fires whenever a player swaps their items between their main hand and offhand. | True |
| `pickupitem` | Fires whenever a player picks up an item. **TriggerVar** can be a pipe-separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `playeranimate` | Fires whenever a player's arm animates due to performing an action. **TriggerVar** can a pipe-separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `playermove` | Fires whenever a player moves. **TriggerVar** can be a tolerance value that dictates how big a movement has to be in order to activate the passive trigger. | True |
| `playermovetoblock` | Fires whenever a player moves from one block location to another. | True |
| `potioneffect` | Fires whenever the state of an entity's potion effect status changes. **TriggerVar** is of the format `(type) (action) (cause)`. Each option is a comma separated list. `type` is a list of [potion effect types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html), `action` is a list of [actions](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityPotionEffectEvent.Action.html) that caused the change in status of the potion effect and `cause` is the [cause](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityPotionEffectEvent.Cause.html) of why the potion effect status changed. Each option can be replaced with a wildcard (`*`), which matches all types/actions/causes. | True |
| `prepareenchant` | Fires whenever a player puts an item in an enchantment table slot. **TriggerVar** can be a pipe-separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `quit` | Fires whenever a player logs off the server. | False |
| `regainhealth` | Fires whenever an entity regenerates health. **TriggerVar** can be a comma-separated list of [health regain reasons](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityRegainHealthEvent.RegainReason.html) | True |
| `resourcepack` | Fires whenever a player's resource pack status changes. **TriggerVar** can be a comma-separated list of [resource pack statuses](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/player/PlayerResourcePackStatusEvent.Status.html) | False |
| `respawn` | Fires whenever a player respawns. | False |
| `rightclickblockcoord` | Fires whenever a player right-clicks a block at a specified location. **TriggerVar** accepts a semi-colon-separated list of locations to listen to, with the format  `worldname,x,y,z`. | True |
| `rightclickblocktype` | Fires whenever a player right-clicks a block. **TriggerVar** can be a comma separated list of block [materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) to listen to. | True |
| `rightclickentity` | Fires whenever a player right-clicks an entity. **TriggerVar** can be a comma separated list of [entity types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) to listen to. | True |
| `rightclickitem` | Fires whenever a player right-clicks. **TriggerVar** can be a pipe-separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `sheepshear` | Fires whenever a player shears a sheep. **TriggerVar** can be a comma-separated list of [dye colors](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html). | True |
| `shoot` | Fires whenever an entity shoots a bow. | True |
| `signbook` | Fires whenever a player edits a book. **TriggerVar** can be a comma-separated list of pages. If specified, the trigger will only activate if the book being edited contains a page specified in the **TriggerVar**. | True |
| `smith` | Fires whenever a player puts an item in a smithing table slot. **TriggerVar** format: `(first) (second) (result)` where arguments can be `any` or a [magic item](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items). | True |
| `spellcast` | Fires whenever an entity has started casting a spell. **TriggerVar** follows the string-based [Spell Filter](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter#string-based-filter). |
| `spellcasted` | Fires whenever an entity has finished casting a spell. **TriggerVar** follows the string-based [Spell Filter](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter#string-based-filter). |
| `spellselect` | Fires whenever a player has selected a spell on a cast item or bound item. **TriggerVar** follows the string-based [Spell Filter](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter#string-based-filter). |
| `spelltarget` | Fires whenever an entity has targeted another entity with a spell. **TriggerVar** follows the string-based [Spell Filter](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter#string-based-filter). |
| `spelltargeted` | Fires whenever an entity has been targeted by another entity with a spell. **TriggerVar** follows the string-based [Spell Filter](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter#string-based-filter). |
| `startfly` | Fires whenever a player starts flying. | True |
| `startglide` | Fires whenever an entity starts gliding. | True |
| `startsneak` | Fires whenever a player starts sneaking. | True |
| `startsprint` | Fires whenever a player starts sprinting. | True |
| `startswim` | Fires whenever an entity starts swimming. | True |
| `stopfly` | Fires whenever a player stops flying. | True |
| `stopglide` | Fires whenever an entity stops gliding. | True |
| `stopsneak` | Fires whenever a player stops sneaking. | True |
| `stopsprint` | Fires whenever a player stops sprinting. | True |
| `stopswim` | Fires whenever an entity stops swimming. | True |
| `takedamage` | Fires whenever an entity takes damage from another entity. **TriggerVar** can be a pipe separated list of [magic items](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items) and [damage causes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html). | True |
| `teleport` | Fires whenever a player teleports. **TriggerVar** can be a comma separated list of [teleport causes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerTeleportEvent.TeleportCause.html). | True |
| `ticks` | Fires on a tick interval defined in **TriggerVar**. | False |
| `worldchange` | Fires whenever a player teleports to another world. **TriggerVar** can be a comma-separated list of world names. | True |

### Event Priority:
An event priority can be appended to your TriggerVar. This will let your server know in which order of priority to handle all event listeners (not just PassiveSpells, but events from other sources too).  E.g. `dismount_highestpriority`

| Priority | Description |
|---|---|
| `highpriority` | Event call is of high importance. |
| `highestpriority` | Event call is critical and must have the final say in what happens to the event. |
| `lowpriority` | Event call is of low importance. |
| `lowestpriority` | Event call is of very low importance and should be run first, to allow other plugins to customise the outcome further. |
| `monitorpriority` | Event is listened to purely for monitoring the outcome of an event. |
| `normalpriority` | Event call is neither important nor unimportant, and maybe run normally. |

### Example:
```yml
darkcloak:
    spell-class: ".PassiveSpell"
    triggers:
        - ticks 20
    spells:
        - darkcloak_invis
    modifiers:
        - lightlevelbelow 7 required
```