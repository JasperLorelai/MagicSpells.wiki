# Description:

Entity data is a configuration section with data needed to summon an entity.



# Mutual Configuration:

All options aren't forced to be constants but may be expressions instead - [functions](Expression#function) for numeric [string](Expression#string) for other types that should be evaluated into the appropriate type.

| Option | Description |
|--------|-------------|
| `entity` | String with a case insensitive [Entity Type](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/EntityType.html#enum-constant-summary). |
| `relative-offset` | [Vector](Other-Data-Types#vector) |
| `glowing` | Boolean |
| `visible-by-default` | Boolean |



# Entity-Specific Configuration:

Note that [Display Entities](#display-entities) are documented separately.

<details>
<summary><h3>
  <a href="https://jasperlorelai.eu/paperdocs/org/bukkit/entity/class-use/Ageable.html#org.bukkit.entity">Ageable</a>
</h3></summary>

| Option | Description |
|--------|-------------|
| `baby` | Boolean |
| `age` | Integer |
</details>



<details>
<summary><h3>
  <a href="https://jasperlorelai.eu/paperdocs/org/bukkit/entity/class-use/Tameable.html#org.bukkit.entity">Tameable</a>
</h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `tamed` | Boolean | `false` |
</details>



<details>
<summary><h3>
  <a href="https://jasperlorelai.eu/paperdocs/org/bukkit/entity/class-use/ChestedHorse.html#org.bukkit.entity">Chested "Horse"</a>
</h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `chested` | Boolean | `false` |
</details>



<details>
<summary><h3>
  <a href="https://jasperlorelai.eu/paperdocs/org/bukkit/entity/class-use/Steerable.html#org.bukkit.entity">Steerable</a>
</h3></summary>

Horses have this too, but in their own section.
| Option | Description | Default |
|--------|-------------|---------|
| `saddled` | Boolean | `false` |
</details>



<details>
<summary><h3><code>dropped_item</code></h3></summary>

| Option | Description |
|--------|-------------|
| `material` | Case insensitive [Material](https://jasperlorelai.eu/paperdocs/org/bukkit/Material.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>falling_block</code></h3></summary>

| Option | Description |
|--------|-------------|
| `material` | [Block Data](Other-Data-Types#block-data) |
</details>



<details>
<summary><h3><code>armor_stand</code></h3></summary>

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
<summary><h3><code>creeper</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `powered` | Boolean | `false` |
</details>



<details>
<summary><h3><code>slime</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `size` | Integer | `0` |
</details>



<details>
<summary><h3><code>enderman</code></h3></summary>

| Option | Description |
|--------|-------------|
| `material` | [Block Data](Other-Data-Types#block-data) |
</details>



<details>
<summary><h3><code>shulker</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `color` | [DyeColor](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |  |
</details>



<details>
<summary><h3><code>sheep</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `sheared` | Boolean | `false` |
| `color` | [DyeColor](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |  |
</details>



<details>
<summary><h3><code>wolf</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `anrgy` | Boolean | `false` |
| `color` | [DyeColor](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |  |
</details>



<details>
<summary><h3><code>mushroom_cow</code></h3></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/MushroomCow.Variant.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>horse</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `saddled` | Boolean | `false` |
| `color` | [Horse Color](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Horse.Color.html#enum-constant-summary) |  |
| `style` | [Horse Style](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Horse.Style.html#enum-constant-summary) |  |
</details>



<details>
<summary><h3><code>rabbit</code></h3></summary>

| Option | Description |
|--------|-------------|
| `type` | [Rabbit Type](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Rabbit.Type.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>llama</code></h3></summary>

| Option | Description |
|--------|-------------|
| `color` | [Llama Color](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Llama.Color.html#enum-constant-summary) |
| `material` | Case insensitive [Material](https://jasperlorelai.eu/paperdocs/org/bukkit/Material.html#enum-constant-summary) as decor. |
</details>



<details>
<summary><h3><code>parrot</code></h3></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Parrot.Variant.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>villager</code></h3></summary>

| Option | Description |
|--------|-------------|
| `type` | [Villager Profession](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Villager.Profession.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>phantom</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `size` | Integer | `0` |
</details>



<details>
<summary><h3><code>pufferfish</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `size` | Integer | `0` |
</details>



<details>
<summary><h3><code>tropical_fish</code></h3></summary>

| Option | Description |
|--------|-------------|
| `color` | [Color](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |
| `pattern-color` | [Pattern Color](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |
| `type` | [Pattern](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/TropicalFish.Pattern.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>cat</code></h3></summary>

| Option | Description |
|--------|-------------|
| `type` | [Cat Type](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Cat.Type.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>panda</code></h3></summary>

| Option | Description |
|--------|-------------|
| `main-gene` | [Panda Gene](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Panda.Gene.html#enum-constant-summary) |
| `hidden-gene` | [Panda Gene](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Panda.Gene.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>fox</code></h3></summary>

| Option | Description |
|--------|-------------|
| `type` | [Fox Type](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Fox.Type.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>axolotl</code></h3></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Axolotl.Variant.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>frog</code></h3></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Frog.Variant.html#enum-constant-summary) |
</details>



<details>
<summary><h3>
  <h1>Display Entities</h1>
</h3></summary>

| Option | Description |
|--------|-------------|
| `transformation` | Config section with options from the [Transformation config](#transformation-config) below. |
| `interpolation-duration` | Integer |
| `interpolation-delay` | Integer |
| `view-range` | Float |
| `shadow-radius` & `shadow-strength` | Float |
| `height` & `width` | Float |
| `billboard` | Can be [one of these](<https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Display.Billboard.html>). |
| `glow-color-override` | [ARGB Color](Other-Data-Types#argb-color) |
| `brightness` | Config section with Integer options `block` & `sky`. |


## Transformation config:

| Option | Description |
|--------|-------------|
| `left-rotation` | [Rotation config](#rotation-config) |
| `right-rotation` | [Rotation config](#rotation-config) |
| `translation` | A string `"x,y,z"` or a config section with those keys. |
| `scale` | A string `"x,y,z"` or a config section with those keys. |


### Rotation config:

Either in:

* **Angle-axis form**: A config section with the following options.
  | Option | Description |
  |--------|-------------|
  | `angle` | Float [Radian](https://en.wikipedia.org/wiki/Radian) |
  | `axis` | [3D unit vector](https://en.wikipedia.org/wiki/Unit_vector); either a string `"x,y,z"` or a config section with those keys. |

* **Quaternion form**: Accepts a string `"x,y,z,w"`, a config section with those keys, or a list with 4 items.


## Display Specific Options:

<details>
<summary><h3><code>block_display</code></h3></summary>

| Option | Description |
|--------|-------------|
| `block` | [Block Data](Other-Data-Types#block-data) |
</details>



<details>
<summary><h3><code>item_display</code></h3></summary>

| Option | Description |
|--------|-------------|
| `item` | [[Magic Item String]] |
| `item-display-transform` | [Item Display Transform](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/ItemDisplay.ItemDisplayTransform.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>text_display</code></h3></summary>

| Option | Description |
|--------|-------------|
| `text` | [Rich Text](Expression#rich-text) |
| `line-width` | Integer |
| `background` | [ARGB Color](Other-Data-Types#argb-color) |
| `text-opacity` | Integer |
| `shadow` | Boolean |
| `see-through` | Boolean |
| `default-background` | Boolean |
| `alignment` | [Text Alignment](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/TextDisplay.TextAlignment.html#enum-constant-summary) |
</details>

</details>
