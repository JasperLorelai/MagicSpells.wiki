

# **PassiveSpell**

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/PassiveSpell.java)
### Description:
Passive spells are different from the rest of the spells in a way that they cannot be casted by the cast command, by cast items (clicking) or as subspells (by another spell like the Multi spell). Instead Passive spells are considered as main spells, and they only cast successfully when the listener listed in `triggers` happens. Only then will the Passive spell process its subspells listed in `spells`.

Based on the trigger is specified the subspells casted are able to target entity that have caused them. For instance, a `takedamage` trigger fires whenever the caster is attacked. Attaching a pain spell with this trigger will hurt the attacker.

### Configuration Options:
|                  Option                 |                                                                             Description                                                                            | Default Value |
|:---------------------------------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-------------:|
|                 `chance`                | The likelihood that the passive spell will activate.                                                                                                               | 100           |
|                 `delay`                 | The amount of time in ticks the passive spell will wait before casting spells                                                                                      |               |
|            `ignore-cancelled`           | Even if the trigger was canceled, maybe through the use of other plugins, the passive spell's sub-spells will still cast when enabled                              |               |
|          `cast-without-target`          | Permits the passive spell to cast spells even when a target isn't available                                                                                        | false         |
|         `send-failure-messages`         | If the casting failed, a message along with a reason will be sent to the caster                                                                                    |               |
|         `cancel-default-action`         | Cancels the default actions that occur when the trigger was fired. Canceling a takedamage trigger would negate the damage. Applies only if the cast was successful | false         |
|        `require-cancelled-event`        | If enabled the trigger must be canceled for the passive spell to cast its sub-spells                                                                               |               |
| `cancel-default-action-when-cast-fails` | Cancels the default actions that occur when the trigger was fired. Canceling a takedamage trigger would negate the damage. Applies only if the cast failed         | false         |
|                `triggers`               | A list of triggers that the passive spell will attach itself to                                                                                                    |               |
|                 `spells`                | A list of spells to cast, in order. **DELAY** cannot be specified as they are not spells                                                                           | empty         |

### Triggers:
**TriggerVar** references the string after the listener seperated by a space. Some listeners have extra data which can be configured here. E.g. `ticks 1`

| **Listener**                  | **Description**                                                                                                                                                                                                                                                               |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `takedamage`                  | **TriggerVar** can be empty, but it does accept a list of [damage causes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html), or items (can include a custom name separated with the `\|` char). This event is cancellable. |
| `givedamage`                  | **TriggerVar** can be empty, but it does accept a list of items (can include a custom name separated with the `\|` char). This event is cancellable. |
| `fataldamage`                 | Listens for the damage that causes player's death. This event is cancellable. |
| `kill`                        | Fires when the player kills any entity. **TriggerVar** limits this list with a list of [entity types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). |
| `death`                       | Fires on player's death. |
| `respawn`                     | Fires on player's respawn event. |
| `join`                        | Fires on player's login to the server. |
| `jump`                        | Fires when the player "jumps" (when the Jump statistic increments). |
| `quit`                        | Fires when the player leaves the server. Too bad this event isn't cancellable. |
| `blockbreak`                  | **TriggerVar** can be emtpy for this to fire on any type of block broken. Otherwise the list can be specified to limit the listener. This event is cancellable. |
| `blockplace`                  | **TriggerVar** can be emtpy for this to fire on any type of block placed. Otherwise the list can be specified to limit the listener. This event is cancellable. |
| `rightclick`                  | Fires whenever the player right clicks a block or air (?) with their main hand while holding an item. The list of items can be specified in **TriggerVar** (can include a custom name separated with the `\|` char). This event is cancellable. |
| `rightclickoffhand`           | Fires whenever the player right clicks a block or air (?) with their offhand while holding an item. The list of items can be specified in **TriggerVar**  (can include a custom name separated with the `\|` char) . This event is cancellable. |
| `rightclickblocktype`         | **TriggerVar** accepts a list of block types to listen to. |
| `rightclickblockcoord`        | **TriggerVar** accepts a list of locations to listen to. The format is `world,x,y,z`, but multiple locations can be specified, separated by the `;` char. This event is cancellable. |
| `rightclickblockcoordoffhand` | **TriggerVar** accepts a list of locations to listen to. The format is `world,x,y,z`, but multiple locations can be specified, separated by the `;` char. This event is cancellable. |
| `leftclickblocktype`          | **TriggerVar** accepts a list of block types to listen to. |
| `leftclickblockcoord`         | **TriggerVar** accepts a list of locations to listen to. The format is `world,x,y,z`, but multiple locations can be specified, separated by the `;` char. This event is cancellable. |
| `rightclickentity`            | **TriggerVar** accepts a list [entity types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) to listen to. This event is cancellable. |
| `rightclickentityoffhand`     | **TriggerVar** accepts a list [entity types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)  to listen to. This event is cancellable. |
| `spellcast`                   | This listens for whenever a spell is "cast", but not "casted". **TriggerVar** can be a list of spell names to whitelist. This event is cancellable. |
| `spellcasted`                 | This listens for whenever a spell is fully casted. **TriggerVar** can be a list of spell names to whitelist. |
| `spelltarget`                 | Listens whenever a  player targets something with a spell. **TriggerVar** can be a list of spell names to whitelist. This event is cancellable. |
| `spelltargeted`               | Listens whenever a player is targeted by a spell. **TriggerVar** can be a list of spell names to whitelist. This event is cancellable. |
| `sprint`                      | Fires whenever the player starts sprinting. This event can be cancelled, but this only happens on the server side. Use meta variables to mess with food, thus stopping a player from sprinting. |
| `stopsprint`                  | Fires whenever the player stops sprinting. This event can be cancelled, but this only happens on the server side. No workaround here. |
| `sneak`                       | Fires whenever the player starts sneaking. This event can be cancelled, but this only happens on the server side. |
| `stopsneak`                   | Fires whenever the player stops sneaking. This event can be cancelled, but this only happens on the server side. |
| `fly`                         | This event fires whenever the player starts flying (double space), if they can fly. This event is cancellable. |
| `stopfly`                     | This event fires whenever the player stops flying (double space), if they can fly. This event is cancellable. |
| `hotbarselect`                | Fires whenever the player selects the item specified in **TriggerVar** (can include a custom name separated with the `\|` char). This event is cancellable. |
| `hotbardeselect`              | Fires whenever the player deselects the item specified in **TriggerVar** (can include a custom name separated with the `\|` char). This event is cancellable. |
| `dropitem`                    | Fires whenever the player attempts to drop the items specified in the **TriggerVar** list (can include a custom name separated with the `\|` char). The list can be empty to trigger for every item. This event is cancellable. |
| `pickupitem`                  | Fires whenever the player attempts to pick up the items specified in the **TriggerVar** list (can include a custom name separated with the `\|` char). The list can be empty to trigger for every item. This event is cancellable. |
| `craft`                       | Fires whenever the player attempts to craft the items specified in the **TriggerVar** list (can include a custom name separated with the `\|` char). The list can be empty to trigger for every item. This event is cancellable. |
| `fish`                        | Fires for all types of fishing events. **TriggerVar** can limit this list to a list of the following: `fish`, `ground`, fail`, or [entity type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). This event is cancellable. |
| `shoot`                       | Fires whenever the player shoots a bow. This event is cancellable. |
| `teleport`                    | Fires for all [teleport causes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerTeleportEvent.TeleportCause.html), but **TriggerVar** can whitelist specific causes. This event is cancellable. |
| `buff`                        | This event ensures the buff spells specified in the passive spell list are always active when possible. |
| `ticks`                       | Fires on interval specified with **TriggerVar** (server ticks). |
| `worldchange` | Fires whenever the player teleports to a specific world or a world listed. **TriggerVar** can be a world or multiple worlds separated by a comma. |
| `gamemodechange` | Fires whenever the player's gamemode is changed. **TriggerVar** can be empty or a specific gamemode to listen to. |
| `magicspellsloaded` | Fires whenever the MagicSpells plugin finishes reloading. |
| `inventoryaction` | Fires when you open or close an inventory (Won't work if you open your own inventory). **TriggerVar** can be empty so it will trigger both on inventory open/close, but you can type `open`/`close` to define when it should trigger. |
| `inventoryclick` | Fires whenever the player performs an inventory action in an inventory. **TriggerVar** format is `(inventoryAction) (itemCurrent) (itemCursor)` - all parameters are optional or have wildcard values. `inventoryAction` is the [Inventory Action](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryAction.html) performed on the item/slot/space, but `null` can be used as a wildcard. `itemCurrent` is the item the player clicked, but `null` can be used as a wildcard. `itemCursor` is the item on the player's cursor. |
| `spellselect` | Fires whenever the player selects a spell on an item. **TriggerVar** can be one spell (internal name) or multiple spells separated by a comma. |
| `potioneffect` | Fires whenever the player the player gets a potion effect applied or cleared. **TriggerVar** format is `(type) (action) (cause)`. All parameters are optional and have wildcards. `type` is the [Potion Effect Type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html), but `*` can be used as a wildcard. `action` is the [Potion Effect Action](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityPotionEffectEvent.Action.html) (what happened), but `*` can be used as a wildcard. `cause` is the [Potion Effect Cause](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityPotionEffectEvent.Cause.html), or source of the event. |
| `resourcepack`                | **TriggerVar** can be one of the following: `loaded`, `declined`, `failed`, or `accepted`. If this listener is used, the passive should have `delay: 0` if no other value is used. There are issues when it uses the default value (`-1`). |
| `enterbed`                    | Fires whenever the player enters a bed. |
| `leavebed`                    | Fires whenever the player leaves a bed. |
| `shearsheep`                  | Fires whenever the player shears a sheep. **TriggerVar** can be used to whitelist [dye color](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) of the sheep. This event can be cancelled. |
| `swaphanditem`                | Fires whenever the player swaps their main hand item to the offhand, or reverse. This event can be cancelled. |
| `startglide`                  | Fires whenever the player starts gliding. This event can be cancelled. |
| `stopglide`                   | Fires whenever the player stops gliding. This event can be cancelled. |
| `signbook`                    | Fires whenever the player signs a book. **TriggerVar** can be used to whitelist this. Only the books that contain a page specified by it would fire. |

### Example:
```yaml
darkcloak:
    spell-class: ".PassiveSpell"
    triggers:
        - ticks 20
    spells:
        - darkcloak_invis
    modifiers:
        - lightlevelbelow 7 required
```