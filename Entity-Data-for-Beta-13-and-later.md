# Description:

Entity data is a configuration section with data needed to summon an entity.



# Mutual Configuration:

All options aren't forced to be constants but may be expressions instead - [functions](Expression#function) for numeric [string](Expression#string) for other types that should be evaluated into the appropriate type.

| Option | Description |
|--------|-------------|
| `entity` | String with a case insensitive [Entity Type](https://jd.papermc.io/paper/1.20/org/bukkit/entity/EntityType.html#enum-constant-summary). |
| `relative-offset` | [Vector](Other-Data-Types#vector) |
| `glowing` | Boolean |
| `visible-by-default` | Boolean |



# Entity-Specific Configuration:

Note that [Display Entities](#display-entities) are documented separately.

<details>
<summary>Ageable</summary>

Applies to [Ageable entities](https://jd.papermc.io/paper/1.20/org/bukkit/entity/class-use/Ageable.html#org.bukkit.entity).
| Option | Description |
|--------|-------------|
| `baby` | Boolean |
| `age` | Integer |
</details>



<details>
<summary>Tameable</summary>

Applies to [Tameable entities](https://jd.papermc.io/paper/1.20/org/bukkit/entity/class-use/Tameable.html#org.bukkit.entity).
| Option | Description | Default |
|--------|-------------|---------|
| `tamed` | Boolean | `false` |
</details>



<details>
<summary>Chested "Horse"</summary>

Applies to [Chested "Horse" entities](https://jd.papermc.io/paper/1.20/org/bukkit/entity/class-use/ChestedHorse.html#org.bukkit.entity).
| Option | Description | Default |
|--------|-------------|---------|
| `chested` | Boolean | `false` |
</details>



<details>
<summary>Steerable</summary>

This applies to [Steerable entities](https://jd.papermc.io/paper/1.20/org/bukkit/entity/class-use/Steerable.html#org.bukkit.entity). Horses have this too, but in their own section.
| Option | Description | Default |
|--------|-------------|---------|
| `saddled` | Boolean | `false` |
</details>



<details>
<summary><code>dropped_item</code></summary>

| Option | Description |
|--------|-------------|
  | `material` | Case insensitive [Material](https://jd.papermc.io/paper/1.20/org/bukkit/Material.html#enum-constant-summary) |
</details>



<details>
<summary><code>falling_block</code></summary>

| Option | Description |
|--------|-------------|
| `material` | [Block Data](Other-Data-Types#block-data) |
</details>



<details>
<summary><code>armor_stand</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `small` | Boolean | `false` |
| `has-arms` | Boolean | `true` |
| `marker` | Boolean | `false` |
| `visible` | Boolean | `true` |
| `has-base-plate` | Boolean | `true` |
| `head-angle` | [Vector](Other-Data-Types#vector) |  |
| `body-angle` | [Vector](Other-Data-Types#vector) |  |
| `left-arm-angle` | [Vector](Other-Data-Types#vector) |  |
| `right-arm-angle` | [Vector](Other-Data-Types#vector) |  |
| `left-leg-angle` | [Vector](Other-Data-Types#vector) |  |
| `right-leg-angle` | [Vector](Other-Data-Types#vector) |  |
</details>



<details>
<summary><code>creeper</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `powered` | Boolean | `false` |
</details>



<details>
<summary><code>slime</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `size` | Integer | 0 |
</details>



<details>
<summary><code>enderman</code></summary>

| Option | Description |
|--------|-------------|
| `material` | [Block Data](Other-Data-Types#block-data) |
</details>



<details>
<summary><code>shulker</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `color` | [DyeColor](https://jd.papermc.io/paper/1.20/org/bukkit/DyeColor.html#enum-constant-summary) |  |
</details>



<details>
<summary><code>sheep</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `sheared` | Boolean | `false` |
| `color` | [DyeColor](https://jd.papermc.io/paper/1.20/org/bukkit/DyeColor.html#enum-constant-summary) |  |
</details>



<details>
<summary><code>wolf</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `anrgy` | Boolean | `false` |
| `color` | [DyeColor](https://jd.papermc.io/paper/1.20/org/bukkit/DyeColor.html#enum-constant-summary) |  |
</details>



<details>
<summary><code>mushroom_cow</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jd.papermc.io/paper/1.20/org/bukkit/entity/MushroomCow.Variant.html#enum-constant-summary) |
</details>



<details>
<summary><code>horse</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `saddled` | Boolean | `false` |
| `color` | [Horse Color](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Horse.Color.html#enum-constant-summary) |  |
| `style` | [Horse Style](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Horse.Style.html#enum-constant-summary) |  |
</details>



<details>
<summary><code>rabbit</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Rabbit Type](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Rabbit.Type.html#enum-constant-summary) |
</details>



<details>
<summary><code>llama</code></summary>

| Option | Description |
|--------|-------------|
| `color` | [Llama Color](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Llama.Color.html#enum-constant-summary) |
| `material` | Case insensitive [Material](https://jd.papermc.io/paper/1.20/org/bukkit/Material.html#enum-constant-summary) as decor. |
</details>



<details>
<summary><code>parrot</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Parrot.Variant.html#enum-constant-summary) |
</details>



<details>
<summary><code>villager</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Villager Profession](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Villager.Profession.html#enum-constant-summary) |
</details>



<details>
<summary><code>phantom</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `size` | Integer | 0 |
</details>



<details>
<summary><code>pufferfish</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `size` | Integer | 0 |
</details>



<details>
<summary><code>tropical_fish</code></summary>

| Option | Description |
|--------|-------------|
| `color` | [Color](https://jd.papermc.io/paper/1.20/org/bukkit/DyeColor.html#enum-constant-summary) |
| `pattern-color` | [Pattern Color](https://jd.papermc.io/paper/1.20/org/bukkit/DyeColor.html#enum-constant-summary) |
| `type` | [Pattern](https://jd.papermc.io/paper/1.20/org/bukkit/entity/TropicalFish.Pattern.html#enum-constant-summary) |
</details>



<details>
<summary><code>cat</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Cat Type](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Cat.Type.html#enum-constant-summary) |
</details>



<details>
<summary><code>panda</code></summary>

| Option | Description |
|--------|-------------|
| `main-gene` | [Panda Gene](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Panda.Gene.html#enum-constant-summary) |
| `hidden-gene` | [Panda Gene](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Panda.Gene.html#enum-constant-summary) |
</details>



<details>
<summary><code>fox</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Fox Type](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Fox.Type.html#enum-constant-summary) |
</details>



<details>
<summary><code>axolotl</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Axolotl.Variant.html#enum-constant-summary) |
</details>



<details>
<summary><code>frog</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Frog.Variant.html#enum-constant-summary) |
</details>



# Display Entities:

| Option | Description |
|--------|-------------|
| `transformation` | Config section with options from the [Transformation config](#transformation-config) below. |
| `teleport-duration` | **Since Beta 14.** Integer |
| `interpolation-duration` | Integer |
| `interpolation-delay` | Integer |
| `view-range` | Float |
| `shadow-radius` & `shadow-strength` | Float |
| `height` & `width` | Float |
| `billboard` | Can be [one of these](<https://jd.papermc.io/paper/1.20/org/bukkit/entity/Display.Billboard.html>). |
| `glow-color-override` | [ARGB Color](Other-Data-Types#argb-color) |
| `brightness` | Config section with Integer options `block` & `sky`. |


## Transformation config:

| Option | Description |
|--------|-------------|
| `left-rotation` | Config section with options from the [Rotation Matrix config](#rotation-matrix-config) below. |
| `right-rotation` | Config section with options from the [Rotation Matrix config](#rotation-matrix-config) below. |
| `translation` | Either a string `"x,y,z"` or a config section with those keys. |
| `scale` | Either a string `"x,y,z"` or a config section with those keys. |


### Rotation Matrix config:

Either in:

* **Angle-axis form**:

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

## Display Specific Options:

<details>
<summary><code>block_display</code></summary>

| Option | Description |
|--------|-------------|
| `block` | [Block Data](Other-Data-Types#block-data) |
</details>



<details>
<summary><code>item_display</code></summary>

| Option | Description |
|--------|-------------|
| `item` | [[Magic Item String]] |
| `item-display-transform` | [Item Display Transform](https://jd.papermc.io/paper/1.20/org/bukkit/entity/ItemDisplay.ItemDisplayTransform.html#enum-constant-summary) |
</details>



<details>
<summary><code>text_display</code></summary>

| Option | Description |
|--------|-------------|
| `text` | [Rich Text](Expression#rich-text) |
| `line-width` | Integer |
| `background` | [ARGB Color](Other-Data-Types#argb-color) |
| `text-opacity` | Integer |
| `shadow` | Boolean |
| `see-through` | Boolean |
| `default-background` | Boolean |
| `alignment` | [Text Alignment](https://jd.papermc.io/paper/1.20/org/bukkit/entity/TextDisplay.TextAlignment.html#enum-constant-summary) |
</details>
