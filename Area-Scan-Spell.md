[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/AreaScanSpell.java)

```yml
spell-class: ".targeted.AreaScanSpell"
```

> [!WARNING]
> Introduced in Beta 13.



# Description:

Capable of searching for blocks within a certain radius and casting spells on them.



# Configuration:

| Option | Description | Type | Default |
|--------|-------------|------|---------|
| `radius` or `x-radius`, `y-radius` & `z-radius` |  | Integer |  |
| `inner-radius` or `inner-x-radius`, `inner-y-radius` & `inner-z-radius` |  | Integer |  |
| `max-blocks` | Max blocks to scan. | Integer |  |
| `tolerance` | Used when determining what falls into the scanned area when `shape` takes the value of `x_cylinder`, `y_cylinder`, `z_cylinder`, or `ellipsoid`. A value lesser than one is more strict (and thus, fewer blocks are scanned), while a value greater than one is more lax (and thus, more blocks are scanned). | Float | 1 |
| `inner-tolerance` | Same as above, but used in the inner radius. |  |  |
| `absolute-offset` or `relative-offset` | Applies an offset to the area being scanned. | Vector string | `"0,0,0"` |
| `shape` | Shape of the scan. Supported options are `box`, `x_cylinder`, `y_cylinder`, `z_cylinder`, and `ellipsoid`. | String | `"box"` |
| `x-variable`, `y-variable` & `z-variable` | If a block is successfully found, its coordinates are saved to the variables specified in these options. This occurs before `location-modifiers` is checked for the block. | String |  |
| `spell` | Defines a sub-spell to cast when a block is successfully found. If the sub-spell supports targeting a location, the block found is supplied as the target. | String |  |
| `point-blank` | When true, the caster's location is targeted instead. | Bool | `false` |
| `block-coords` | The blocks scanned when casting the spell are reached by applying an offset to the origin location of the spell. When `block-coords: true`, the origin's coordinates are modified to be block coordinates, eliminating the fractional component of the coordinates. | Bool | `false` |
| `fail-if-not-found` |  | Bool | `true` |
| `power-affects-radius` |  | Bool | `true` |
| `power-affects-max-blocks` |  | Bool | `true` |
| `blocks` | When defined, any blocks scanned must match at least one of the block data specified. | Block data string list |  |
| `denied-blocks` | When defined, any blocks scanned must not match any of the block data specified. | Block data string list |  |
| `scan-modifiers` | Location modifiers which checked against each block in the scan. `location-modifiers` are only checked for the initial block. | String list | |
