# Zone Configuration:

**No Magic Zones** are defined in `zones.yml`. The region can be defined by two points for a cuboid region or a [**WorldGuard**](https://dev.bukkit.org/projects/worldguard) region.

| Option | Description | Variable Type | Default Value |
|--------|-------------|---------------|---------------|
| `enabled` | Defines if the plugin should load this zone. | Boolean | true |
| `type` | Valid zone types: [`cuboid`](#cuboid) or [`worldguard`](#world-guard). | String | null |
| `priority` | The priority of the zone is considered when multiple zones are overlapping. Scroll below for more info about [Zone Processing](#zone-processing). | Integer | 0 |
| `message` | String sent to the caster if the spell failed due to the caster being in this zone. | String | "You are in a no-magic zone." |
| `allow-all` | Defines whether all spells should be allowed in the zone. Scroll below for more info about [Zone Processing](#zone-processing). | Boolean | false |
| `disallow-all` | Defines whether all spells should be disallowed in the zone. Scroll below for more info about [Zone Processing](#zone-processing). | Boolean | true |
|| This spell supports [[Spell Filter]] options. ||



## Zone Type-Specific Configuration:

## Cuboid:

| Option | Description | Variable Type | Default Value |
|---|---|---|---|
| `world` | Defines the world location of the zone. | String | null |
| `point1` | Defines the first corner of the cuboid. This is a string in the format "x,y,z" (e.g. `10,100,0`). | String | null |
| `point2` | Same as above, but for the second corner. | String | null |


## World Guard:

| Option | Description | Variable Type | Default Value |
|---|---|---|---|
| `world` | Defines the world location of the zone. | String | null |
| `region` | Define the WorldGuard region name to use the cuboid location. | String | null |



# Zone Processing:

When a spell is cast the no magic zones are processed in the order based on defined `priority`. Higher priority means the zone will be processed first. When a zone is processed, it performs the following checks:
  1. If `denied-spells` or `denied-spell-tags` is defined and the spell is in that list, then the spell will be disallowed and zone processing will stop.
  2. If `spells` or `spell-tags` are defined and the spell is in that list, then the spell will be allowed and zone processing will stop.
  3. If `disallow-all` is true and **1.** is not set, the spell will be disallowed and zone processing will stop.
  4. If `allow-all` is true and **2.** is not set, then the spell will be allowed and zone processing will stop.
  5. If none of the above checks succeeds, then zone processing will continue to the next zone.
  6. If there are no more zones to check, then the spell will be allowed.
