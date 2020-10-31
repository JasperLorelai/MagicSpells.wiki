# **PassiveSpell**

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/PassiveSpell.java)
### Description:
Passive spells are different from the rest of the spells in a way that they cannot be casted by the cast command, by cast items (clicking) or as subspells (by another spell like the Multi spell). Instead Passive spells are considered as main spells, and they only cast successfully when the listener listed in `triggers` happens. Only then will the Passive spell process its subspells listed in `spells`.

Based on the trigger is specified the subspells casted are able to target entity that have caused them. For instance, a `takedamage` trigger fires whenever the caster is attacked. Attaching a pain spell with this trigger will hurt the attacker.

### Configuration Options:
| Option | Description | Default Value |
| ------ | ----------- | ------------- |
| `chance` | The likelihood that the passive spell will cast its subspells. | 100 |
| `delay` | The amount of time in ticks the passive spell will wait before casting spells. The `resourcepack` trigger **requires** this to be 0 or greater - synchronous execution. If this is greater than 0, the event the passive spell is listening to cannot be cancelled.  | -1 |
| `ignore-cancelled` | Even if the trigger was cancelled, for instance through the use of other plugins, the passive spell's sub-spells will still cast when enabled. | true |
| `cast-without-target` | Permits the passive spell to cast targeted spells even when a target isn't available. | false |
| `send-failure-messages` | If the casting failed, a message along with a reason will be sent to the caster. | false |
| `cancel-default-action` | Cancel the event that activated this passive spell. For example, cancelling a takedamage trigger would negate the damage. | false |
| `require-cancelled-event` | If enabled the trigger must be cancelled for the passive spell to cast its subspells. | false |
| `cancel-default-action-when-cast-fails` | Cancels the event even if the passive spell failed. | false |
| `triggers` | A list of triggers that the passive spell will attach itself to. | Empty |
| `spells` | A list of spells to cast, in order. **DELAY** cannot be specified like in the [MulitSpell](https://github.com/TheComputerGeek2/MagicSpells/wiki/MultiSpell), but you can use [Cast Modes](. | Empty |

### Triggers:
**TriggerVar** references the string after the listener separated by a space. Some listeners have extra data which can be configured here. E.g. `ticks 1`

| **Listener** | **Description** | **Cancellable** |
| ------------ | --------------- | --------------- |
| `takedamage` | Fires wheenver an entity takes damage. **TriggerVar** can be empty, but it does accept a list of [damage causes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html), or items (can include a custom name separated with the `\|` char). | **True** |
| `givedamage` | Fires whenever an entity deals damage to another. **TriggerVar** can be empty, but it does accept a list of items (can include a custom name separated with the `\|` char). | **True** |
| `fataldamage` | Fires whenever fatal damage causes an entity's death. | **True** |
| `kill` | Fires when an entity kills another. **TriggerVar** limits this list with a list of [entity types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). | **False** |
| `death` | Fires whenever an entity dies. | **False** |
| `respawn` | Fires on player's respawn event. | **False** |
| `join` | Fires on player's login to the server. | **False** |
| `jump` | Fires when a player "jumps" (when the Jump statistic increments). | **False** |
| `quit` | Fires when a player leaves the server. Too bad this event isn't cancellable. | **False** |
| `hitarrow` | Fires whenever a player hits an entity with an arrow shot from a bow. **TriggerVar** has to be a bow or multiple bows seperated by the `\|` character. | **True** |
| `misarrow` | Fires whenever a player misses an arrow shot from a bow. **TriggerVar** has to be a bow or multiple bows seperated by the `\|` character. | **False** |
| `blockbreak` | Fires whenever a player breaks a block. **TriggerVar** can be emtpy for this to fire on any type of block broken. Otherwise the list can be specified to limit the listener. | **True** |
| `blockplace` | Fires whenever a player places a block. **TriggerVar** can be emtpy for this to fire on any type of block placed. Otherwise the list can be specified to limit the listener. | **True** |
| `rightclickitem` | Fires whenever a player right clicks a block or airwhile holding an item. The list of items can be specified in **TriggerVar** (can include a custom name separated with the `\|` char). | **True** |
| `rightclickblocktype` | Fires whenever a player right clicks the specified block type. **TriggerVar** accepts a list of block types to listen to. | **True** |
| `rightclickblockcoord` | Fires whenever a player right clicks the block at the specified location. **TriggerVar** accepts a list of locations to listen to. The format is `world,x,y,z`, but multiple locations can be specified, separated by the `;` char. | **True** |
| `leftclickblocktype` | Fires whenever a player right clicks the specified block type. **TriggerVar** accepts a list of block types to listen to. | **True** |
| `leftclickblockcoord` | Fires whenever a player right clicks the block at the specified location. **TriggerVar** accepts a list of locations to listen to. The format is `world,x,y,z`, but multiple locations can be specified, separated by the `;` char. | **True** |
| `rightclickentity` | Fires whenever a player right clicks an entity. **TriggerVar** accepts a list of [entity types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) to listen to. | **True** |
| `spellcast` | Fires whenever a spell is "cast", but not "casted". **TriggerVar** can be a list of spell names to whitelist. | **True** |
| `spellcasted` | Fires whenever a spell is **casted**. **TriggerVar** can be a list of spell names to whitelist. | **False** |
| `spelltarget` | Fires whenever an entity targets something with a spell. **TriggerVar** can be a list of spell names to whitelist. | **True** |
| `spelltargeted` | Fires whenever an entity is targeted by a spell. **TriggerVar** can be a list of spell names to whitelist. | **True** |
| `startsprint` | Fires whenever a player starts sprinting. This event can be cancelled, but this only happens on the server side. Use meta variables to mess with food, thus stopping a player from sprinting. | **False** |
| `stopsprint` | Fires whenever a player stops sprinting. This event can be cancelled, but this only happens on the server side. No workaround here. | **False** |
| `startsneak` | Fires whenever a  player starts sneaking. This event can be cancelled, but this only happens on the server side. | **False** |
| `stopsneak` | Fires whenever a player stops sneaking. This event can be cancelled, but this only happens on the server side. | **False** |
| `startswim` | Fires whenever a player starts swimming. | **True** |
| `stopswim` | Fires whenever a player starts swimming. | **True** |
| `startfly` | Fires whenever a player starts flying (double space), if they can fly. | **True** |
| `stopfly` | Fires whenever a player stops flying (double space), if they can fly. | **True** |
| `hotbarselect` | Fires whenever a player selects the item specified in **TriggerVar** using the [Cast Item format](https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-Items). | **True** |
| `hotbardeselect` | Fires whenever a player deselects the item specified in **TriggerVar** using the [Cast Item format](https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-Items). | **True** |
| `dropitem` | Fires whenever a player attempts to drop the items specified in the **TriggerVar** list separated by commas - using the [Cast Item format](https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-Items). The list can be empty to trigger for every item. | **True** |
| `pickupitem` | Fires whenever an entity attempts to pick up the items specified in the **TriggerVar** list (can include a custom name separated with the `\|` char). The list can be empty to trigger for every item. | **True** |
| `craft` | Fires whenever a player attempts to craft the items specified in the **TriggerVar** list separated with commas -  using the [Cast Item format](https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-Items). The list can be empty to trigger for every item. | **True** |
| `fish` | Fires for a player on all types of fishing events. **TriggerVar** can limit this list to a list of the following: `fish`, `ground`, `fail`, or [entity type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). | **True** |
| `shoot` | Fires whenever an entity shoots a bow. | **True** |
| `teleport` | Fires whenever a player teleports. **TriggerVar** can whitelist specific [teleport causes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerTeleportEvent.TeleportCause.html). | **True** |
| `buff` | This event ensures the buff spells specified in the passive spell list are always active when possible for all entities. | **False** |
| `ticks` | Fires for all entities on interval specified with **TriggerVar** (server ticks). | **False** |
| `worldchange` | Fires whenever a player teleports to a specific world or a world listed. **TriggerVar** can be a world or multiple worlds separated by a comma. | **True** |
| `gamemodechange` | Fires whenever a player's gamemode is changed. **TriggerVar** can be empty or a specific gamemode to listen to. | **True** |
| `magicspellsloaded` | Fires for all entities whenever the MagicSpells plugin finishes reloading. | **False** |
| `inventoryaction` | Fires when a player opens or closes an inventory (Won't work if you open for their own). **TriggerVar** can be empty so it will trigger both on inventory open/close, but you can type `open`/`close` to define when it should trigger. This event is only cancellable on the `open` action. | **True** (if `open`) |
| `inventoryclick` | Fires whenever a player performs an inventory action in an inventory. **TriggerVar** format is `(inventoryAction) (itemCurrent) (itemCursor)` - all parameters are optional or have wildcard values. `inventoryAction` is the [Inventory Action](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryAction.html) performed on the item/slot/space, but `null` can be used as a wildcard. `itemCurrent` is the item the player clicked, but `null` can be used as a wildcard. `itemCursor` is the item on the player's cursor. The item format is the [Cast Item format](https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-Items). | **False** |
| `spellselect` | Fires whenever a player selects a spell on a cast item or bound item. **TriggerVar** can be one spell (internal name) or multiple spells separated by a comma. | **False** |
| `potioneffect` | Fires whenever an entity gets a potion effect applied or cleared. **TriggerVar** format is `(type) (action) (cause)`. All parameters are optional and have wildcards. `type` is the [Potion Effect Type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html), but `*` can be used as a wildcard. `action` is the [Potion Effect Action](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityPotionEffectEvent.Action.html) (what happened), but `*` can be used as a wildcard. `cause` is the [Potion Effect Cause](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityPotionEffectEvent.Cause.html), or source of the event. | **True** |
| `resourcepack` | Fires whenever a player's resource pack status changes. **TriggerVar** can be one of the following: `loaded`, `declined`, `failed`, or `accepted`. | **False** |
| `enterbed` | Fires whenever a player enters a bed. | **True** |
| `leavebed` | Fires whenever a player leaves a bed. | **True** |
| `sheepshear` | Fires whenever a player shears a sheep. **TriggerVar** can be used to whitelist [dye color](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) of the sheep. | **True** |
| `offhandswap` | Fires whenever a player swaps their main hand item to the offhand, or reverse - uses the [Cast Item format](https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-Items). | **True** |
| `startglide` | Fires whenever a player starts gliding. | **True** |
| `stopglide` | Fires whenever a player stops gliding. | **True** |
| `signbook` | Fires whenever a player signs (edits) a book. **TriggerVar** can be used to whitelist this. Only the books that contain a page specified by it would fire. | **False** |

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