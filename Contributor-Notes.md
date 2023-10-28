> [!NOTE]
> **To Wiki Contributors:**
>
> Below is the changelog for Beta 13. If you want to document something from it or notice that it has been documented, please remove it from this page. Please leave a version notice for the documented item because as of writing we support Beta 11 through 13.
>
> After the changelog is documented, we should revisit all options and mark if they support GVR expressions.

---
# GVR Spell Options:

Here's a list of spell options added that configure GVR behaviour in spells.</summary>

| Class | Option and its default |
|-------|------------------------|
| `ItemSpray` spell effect | `resolve-force-per-item: false` |
| ClaritySpell | `constant-multiplier: true` |
| CombustSpell | `constant-fire-tick-damage: true` |
| ConfusionSpell | `power-affects-radius: true` |
| DamageEmpowerSpell | `constant-damage-multiplier: true` |
| DestroySpell | `resolve-damage-per-block: false`<br>`resolve-velocity-per-block: false`<br>`resolve-max-height-per-block: false`<br>`resolve-velocity-type-per-block: false` |
| DodgeSpell | `constant-distance: true` |
| DotSpell | `power-affects-damage: true` |
| DowseSpell | `power-affects-radius: true` |
| DrainlifeSpell | `power-affects-amount: true` |
| EmpowerSpell | `constant-multiplier: true` |
| EntombSpell | `power-affects-duration: true` |
| ExplodeSpell | `power-affects-explosion-size: true`<br>`power-affects-damage-multiplier: true` |
| FarmSpell | `power-affects-radius: true`<br>`resolve-growth-per-crop: false`<br>`resolve-crop-type-per-crop: false` |
| FireballSpell | `power-affects-damage-multiplier: true`<br>`power-affects-no-explosion-damage: true` |
| FlamewalkSpell | `constant-radius: true`<br>`constant-fire-ticks: true` |
| ForcebombSpell | `power-affects-force: true` |
| ForcepushSpell | `power-affects-force: true` |
| GeyserSpell | `power-affects-damage: true`<br>`power-affects-velocity: true` |
| GlowSpell | `power-affects-duration: true` |
| HealSpell | `power-affects-heal-amount: true` |
| HomingProjectileSpell | `power-affects-velocity: true` |
| LeapSpell | `power-affects-velocity: true` |
| LightningSpell | `power-affects-additional-damage: true` |
| MagnetSpell | `power-affects-radius: true`<br>`power-affects-velocity: true`<br>`resolve-velocity-per-item: false` |
| ManaRegenSpell | `constant-regen-mod-amt: true` |
| ManaSpell | `power-affects-mana: true` |
| ModifyCooldownSpell | `power-affects-seconds: true`<br>`power-affects-multiplier: true` |
| PainSpell | `power-affects-damage: true` |
| PhaseSpell | `power-affects-max-distance: true` |
| PurgeSpell | `power-affects-radius: true` |
| ReflectSpell | `constant-reflected-spell-power-multiplier: true` |
| RemoveMarksSpell | `power-affects-radius: true` |
| RepairSpell | `resolve-repair-amount-per-item: false` |
| ReplaceSpell | `resolve-duration-per-block: false` |
| ResistSpell | `constant-multiplier: true` |
| SeeHealthSpell | `constant-symbol: true`<br>`constant-bar-size: true` |
| SilenceSpell | `power-affects-duration: true` |
| SpellHasteSpell | `power-affects-cast-time-mod-amt: true`<br>`power-affects-cooldown-mod-amt: true`<br>`constant-cast-time-mod-amt: true`<br>`constant-cooldown-mod-amt: true` |
| StunSpell | `power-affects-duration: true` |
| ThrowBlockSpell | `power-affects-damage: true` |
| VelocitySpell | `power-affects-speed: true` |
| VolleySpell | `resolve-options-per-arrow: false` |
| WallSpell | `power-affects-wall-width: true`<br>`power-affects-wall-height: true`<br>`power-affects-wall-duration: true` |
| WindglideSpell | `constant-height: true`<br>`constant-velocity: true` |
| WindwalkSpell | `constant-max-y: true`<br>`constant-fly-speed: true`<br>`constant-max-altitude: true` |



---
# Entity Data Changes:

- Added `glowing` (bool).
* Added `color` to Shulker in entity data ([list](<https://jd.papermc.io/paper/1.20/org/bukkit/DyeColor.html>)).
- Added entity types: `block_display`, `item_display`, and `text_display`. This refers to the new [Display entities added in 1.19.4](<https://minecraft.wiki/w/Display>).

**Below are new options related to Display entities.**


## Mutual Options:

| Option | Description |
|--------|-------------|
| `transformation` | Config section with options from the [Transformation config](#transformation-config) below. |
| `interpolation-duration` | Integer |
| `interpolation-delay` | Integer |
| `view-range` | Float |
| `shadow-radius` & `shadow-strength` | Float |
| `height` & `width` | Float |
| `billboard` | Can be [one of these](<https://jd.papermc.io/paper/1.20/org/bukkit/entity/Display.Billboard.html>). |
| `glow-color-override` | Color |
| `brightness` | Config section with Integer options `block` & `sky`. |


#### Transformation config:

| Option | Description |
|--------|-------------|
| `left-rotation` | Config section with options from the [Rotation Matrix config](#rotation-matrix-config) below. |
| `right-rotation` | Config section with options from the [Rotation Matrix config](#rotation-matrix-config) below. |
| `translation` | Either a string `"x,y,z"` or a config section with those keys. |
| `scale` | Either a string `"x,y,z"` or a config section with those keys. |


#### Rotation Matrix config:

Either in:

* Angle-axis form:
*
| Option | Description |
|--------|-------------|
| `angle` | Float |
| `axis` | Either a string `"x,y,z"` or a config section with those keys. |

* **Quaternion form**, which accepts either a string `"x,y,z,w"`, a config section with those keys, or a list with 4 items.
```yml
# Config
...-rotation:
  x: #x
  y: #y
  z: #z
  w: #w
# List
...-rotation:
  - #x
  - #y
  - #z
  - #w
```


## Block Display Options:

Accepts a key `block` with a Block Data string value.


## Item Display Options:

| Option | Description |
|--------|-------------|
| `item` | Magic Item |
| `item-display-transform` |  Can be [one of these](https://jd.papermc.io/paper/1.20/org/bukkit/entity/ItemDisplay.ItemDisplayTransform.html). |


## Text Display Options:

| Option | Description |
|--------|-------------|
| `line-width` | Integer |
| `background` | Hex color, but with support for Alpha `#AARRGGBB`. |
| `text-opacity` | Integer |
| `shadow` | Boolean |
| `see-through` | Boolean |
| `default-background` | Boolean |
| `alignment` | Can be [one of these](https://jd.papermc.io/paper/1.20/org/bukkit/entity/TextDisplay.TextAlignment.html). |
