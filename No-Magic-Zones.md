# Zone Configuration:

**No Magic Zones** are defined in `zones.yml`.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `enabled` | Defines if the plugin should load this zone. | Boolean | `true` |
| `type` |  | [Zone Type](#zone-type) | `none` |
| `priority` | The priority of the zone is considered when multiple zones overlap. Scroll below for more info about [Zone Processing](#zone-processing). | Integer | `0` |
| `message` | String sent to the caster if the spell failed due to the caster being in this zone. | String | `"You are in a no-magic zone."` |
| `allow-all` | Defines whether all spells should be allowed in the zone. Scroll below for more info about [Zone Processing](#zone-processing). | Boolean | `false` |
| `disallow-all` | Defines whether all spells should be disallowed in the zone. Scroll below for more info about [Zone Processing](#zone-processing). | Boolean | `true` |
|| This also supports [[Spell Filter]] options. ||



# Zone Processing:

Steps done:
- If `disallow-all` is `true`, the spell will be disallowed and processing will stop.
- If `allow-all` is `true`, the spell will be allowed and processing will stop.
- If the spell passes the [[Spell Filter]], it will be allowed.



# Zone Type:

### `cuboid`:

| Option | Description | Type |
|:-------|:------------|:----:|
| `world` | Defines the world location of the zone. | String |
| `point1` | Defines the first corner of the cuboid. This is a string in the format "x,y,z" (e.g. `10,100,0`). | String |
| `point2` | Same as above. | String |


### `worldguard`:

> [!IMPORTANT]
> Requires [**WorldGuard**](https://dev.bukkit.org/projects/worldguard).

| Option | Description | Type |
|:-------|:------------|:----:|
| `world` | Defines the world location of the zone. | String |
| `region` | Define the WorldGuard region name to use the cuboid location. | String |



---
<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2><i>Magic without writing Java</i></h2>
    <h6><i>This is just some padding so that the header linking experience is better.</i></h6>
    <br>
    <img src="https://files.jasperlorelai.eu/magicspells/images/readme_icon.png" alt="MagicSpells Icon">
    <hr>
</div>
