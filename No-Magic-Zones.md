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