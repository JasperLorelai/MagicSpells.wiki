# Configuration

### Links:

* [General Configuration](https://github.com/TheComputerGeek2/MagicSpells/wiki/General-Configuration)
* [Mana Configuration](https://github.com/TheComputerGeek2/MagicSpells/wiki/Mana-Configuration)
* [Spell Configuration](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Configuration)

#### On this page:

* [No Magic Zones](#no-magic-zones)
* [Entity Data Configuration](#entity-data-configuration)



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


