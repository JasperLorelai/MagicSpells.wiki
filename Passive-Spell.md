# **PassiveSpell**

### Description:
Passive spells are different from the rest of the spells in a way that they cannot be casted by the cast command, by cast items (clicking) or as subspells (by another spell like the Multi spell). Instead Passive spells are considered as main spells, and they only cast successfully when the listener listed in `triggers` happens. Only then will the Passive spell process its subspells listed in `spells`.

Based on the trigger is specified the subspells casted are able to target entity that have caused them. For instance, a `takedamage` trigger fires whenever the caster is attacked. Attaching a pain spell with this trigger will hurt the attacker.

### Configuration Options
| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| triggers | A list of triggers that the passive spell will attach itself to | empty |
| chance | The likelihood that the passive spell will successfully cast its spells | 100 |
| cast-without-target | Permits the passive spell to cast spells even when a target isn't available | false |
| delay | The amount of time in ticks the passive spell will wait before casting spells | -1 |
| cancel-default-action | Cancels the default actions that occur when the trigger was fired. Canceling a takedamage trigger would negate the damage. Applies only if the cast was successful | false |
| cancel-default-action-when-cast-fails | Cancels the default actions that occur when the trigger was fired. Canceling a takedamage trigger would negate the damage. Applies only if the cast failed | false |
| ignore-cancelled | Even if the trigger was canceled, maybe through the use of other plugins, the passive spell's sub-spells will still cast when enabled | true |
| require-cancelled-event | If enabled the trigger must be canceled for the passive spell to cast its sub-spells | false |
| send-failure-messages | If the casting failed, a message along with a reason will be sent to the caster | false |
| spells | A list of spells to cast, in order. **DELAY** cannot be specified as they are not spells  | empty |

### Triggers

| Option  | Fire Condition | Additional Information |
| ------------- | ------------- | ------------- |
| blockbreak | Fires when a block is broken | Specific materials can be defined and separated by a ``,`` Example: grass,coal |
| blockplace | Fires when a block is placed | Specific materials can be defined and separated by a ``,`` Example: grass,coal |
| buff | Fires when the plugin is enabled | All sub-spells must be a **Buff** Spell |
| craft | Fires when a player crafts an item | Specific materials can be defined and separated by a ``,`` Example: ironsword, torch |
| death | Fires when a player dies |  |
| dropitem | Fires when a player dies | Specific materials can be defined and separated by a ``,`` Example: grass,coal |
| enterbed | Fires when a player enters a bed |  |
| fataldamage | Fires when a player takes damage that would have killed them |  |
| fish | Fires when a player attempts to fish | You are able to define the fishing state that you want the spells to trigger from. ``ground`` activates if the player fishes a block, ``fish`` activates if the player successfully catches a fish, ``fail`` activates if they failed to catch a fish. Otherwise, you can define what entity-type must be fished for the spells to cast |
| fly | Fires when a player starts to fly | This is a child of the fly listener. This listener has an event that comes in different forms and therefore has different triggers supporting each one. |
| stopfly | Fires when a player stops flying | This is a child of the fly listener. This listener has an event that comes in different forms and therefore has different triggers supporting each one. |
| givedamage | Fires when a player deals damage to an entity | Specific materials can be defined and separated by a ``,`` Example: ironsword, torch |
| startglide | Fires when a player starts gliding |  |
| stopglide | Fires when a player stops flying | This is a child of the glide listener. This listener has an event that comes in different forms and therefore has different triggers supporting each one. |
| hotbarselect | Fires when a player selects an item from their hotbar | This is a child of the hotbar listener. This listener has an event that comes in different forms and therefore has different triggers supporting each one. |
| hotbardeselect | Fires when a player de-selects an item from their hotbar | This is a child of the hotbar listener. This listener has an event that comes in different forms and therefore has different triggers supporting each one. |
| join | Fires when a player joins the server |  |
| jump | Fires when a player jumps |  |
| kill | Fires when a player kills an entity | You can define a specific entity-type that must be killed in order for the spells to cast. |
| leavebed | Fires when a player leaves a bed |  |
| leftclickblockcoord | Fires when a player left-clicks a block in a specified co-ordinate | Specific co-ordinates, can be defined and separated by a ``;`` Example: spawn,0,0,0;build,231,76,283 |
| leftclickblocktype | Fires when a player left-clicks a block with a specific material | Specific materials can be defined and separated by a ``,`` Example: grass,stone |
| swaphanditem | Fires when a player swaps an item from their mainhand to offhand and vice-versa | |
| pickupitem | Fires when a player picks up an item | Specific materials can be defined and separated by a ``,`` Example: grass,coal |
| quit | Fires when a player quits the server |  |
| resourcepack | Fires when a player tries to download a resource pack | You are able to define the state(s) of the event in which the trigger will only fire. ``loaded`` activates the spells when the resource-pack successfully loaded. ``declined`` activates the spells when the player refuses to download the pack. ``failed`` activates the spells when the resource pack failed to downloaded. ``accepted`` activates the spells when the player downloads the pack |
| respawn | Fires when a player respawns |  |
| rightclickblockcoord | Fires when a player right-clicks a block in a specified co-ordinate | Specific co-ordinates, can be defined and separated by a ``;`` Example: spawn,0,0,0;build,231,76,283 |
| rightclickblocktype | Fires when a player right-clicks a block with a specific material | Specific materials can be defined and separated by a ``,`` Example: grass,stone |
| rightclickentity | Fires when a player right-clicks an entity | You can define a specific entity-type that must be right clicked in order for the spells to cast. |
| rightclickitem | Fires when a player right-clicks an item | Specific materials can be defined and separated by a ``,`` Example: grass,stone |
| sheepshear | Fires when a player shears a sheep | Specific dye colors can be defined and separated by a ``,`` Example: red,blue |
| shoot | Fires when a player shoots a bow | |
| sneak | Fires when a player sneaks | |
| stopsneak | Fires when a player stops sneaking | This is a child of the sneak listener. This listener has an event that comes in different forms and therefore has different triggers supporting each one. |
| spellcast | Fires when a player cast a spell | A list of specific valid spells can be defined |
| spellcasted | Fires when a player successfully casts a spell | A list of specific valid spells can be defined |
| spelltarget | Fires when a player casted a spell that got a target | A list of specific valid spells can be defined |
| spelltargeted | Fires when a player was a target of a spell | A list of specific valid spells can be defined |
| sprint | Fires when a player starts sprinting | |
| stopsprint | Fires when a player stops sprinting | This is a child of the sprint listener. This listener has an event that comes in different forms and therefore has different triggers supporting each one. |
| takedamage | Fires when a player take damage | Specific [damage cause](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) can be defined and separated by a ``,`` Example: ENTITY_ATTACK, FALL |
| teleport | Fires when a player teleport | You can define a specific teleport cause like ``plugin`` that must occur for the sub-spells to cast |
| ticks | Fires when repeatedly at a specified interval | Ticks 20 would fire the passive spell every 20 ticks, or other known as 1 second. {1 tick = 0.05 seconds} |

**Example:**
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