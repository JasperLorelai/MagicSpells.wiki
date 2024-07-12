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
| `gravity` | Boolean |
| `silent` | Boolean |
| `velocity` | [Vector](Other-Data-Types#vector) |
| `yaw` | [Angle](Other-Data-Types#angle), `~0` by default. |
| `pitch` | [Angle](Other-Data-Types#angle), `~0` by default. |
| `scoreboard-tags` | List of [string expressions](Expression#string) |
| `delayed-entity-data` | [Delayed Modification](#delayed-modification) List |



# Delayed Modification:

A list of delayed modifications to the initial entity data. Each entry in the list has the following options:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `entity-data` | Entity Data to be applied. | Config |  |
| `interval` | If greater than `0`, specifies the interval in ticks between applications of `entity-data`. | Long (Int) | `0` |
| `iterations` | If greater than `0`, specifies how many times the effect will appear | Long (Int) | `0` |
| `delay` | Specifies a delay in ticks before `entity-data` is first applied. | Long (Int) | `1` |

Note: if `iterations <= 0` and `interval <= 0`, the entry will only be applied once.


## Example:

```yml
Item-Display-Example-TMulti:
    spell-class: ".TargetedMultiSpell"
    spells:
        - Item-Display-Example
        
Item-Display-Example: 
    spell-class: ".targeted.DummySpell"
    effects:
        0:
            position: target
            effect: entity
            entity:
                entity: item_display
                item: golden_sword
                glowing: false
                silent: true
                gravity: true
                visible-by-default: true
                scoreboard-tags: ""
                iterations: 1
                duration: 20
                velocity: 0,0,0
                relative-offset: 0,2,0
                billboard: none
                transformation:
                    left-rotation: "0,0,0,1"
                    right-rotation: "0,0,0,1"
                    translation: "0,0,0"
                    scale: "1,1,1"                  
                delayed-entity-data:
                  - delay: 5
                    interval: 1
                    iterations: 1
                    entity-data:
                        item: iron_sword
                  - delay: 10
                    interval: 1
                    iterations: 1
                    entity-data:
                        item: diamond_sword
```



# Entity-Specific Configuration:

Note that [Display Entities](#display-entities) are documented separately.

<details>
<summary>
  <a href="https://jasperlorelai.eu/paperdocs/org/bukkit/entity/class-use/LivingEntity.html#org.bukkit.entity">Living Entity</a>
</summary>

| Option | Description |
|--------|-------------|
| `ai` | Boolean |
| `equipment` | [Equipment Config](#equipment-config) |

## Equipment Config:

[[Magic Item String]] options:
- `main-hand`
- `off-hand`
- `helmet`
- `chestplate`
- `leggings`
- `boots`

</details>



<details>
<summary>
  <a href="https://jasperlorelai.eu/paperdocs/org/bukkit/entity/class-use/Mob.html#org.bukkit.entity">Mob</a>
</summary>

| Option | Description |
|--------|-------------|
| `equipment` | Config section containing either of the [drop-chance options](#equipment-config) for the respective equipment slots or `body` [[Magic Item String]] option. |

## Drop-Chance Options:

- Sets the `float` drop chance of the specified slot's item.
    * Chance of `0` will never drop.
    * Chance of `1` will always drop if killed by a player.
    * Chance greater than `1` will always drop if killed by anything.
- Options:
    * `main-hand-drop-chance`
    * `off-hand-drop-chance`
    * `helmet-drop-chance`
    * `chestplate-drop-chance`
    * `leggings-drop-chance`
    * `boots-drop-chance`
    * `body-drop-chance`

</details>



<details>
<summary>
  <a href="https://jasperlorelai.eu/paperdocs/org/bukkit/entity/class-use/Ageable.html#org.bukkit.entity">Ageable</a>
</summary>

| Option | Description |
|--------|-------------|
| `baby` | Boolean |
| `age` | Integer |
</details>



<details>
<summary>
  <a href="https://jasperlorelai.eu/paperdocs/org/bukkit/entity/class-use/Tameable.html#org.bukkit.entity">Tameable</a>
</summary>

| Option | Description | Default |
|--------|-------------|---------|
| `tamed` | Boolean | `false` |
</details>



<details>
<summary>
  <a href="https://jasperlorelai.eu/paperdocs/org/bukkit/entity/class-use/ChestedHorse.html#org.bukkit.entity">Chested "Horse"</a>
</summary>

| Option | Description | Default |
|--------|-------------|---------|
| `chested` | Boolean | `false` |
</details>



<details>
<summary>
  <a href="https://jasperlorelai.eu/paperdocs/org/bukkit/entity/class-use/Steerable.html#org.bukkit.entity">Steerable</a>
</summary>

Horses have this too, but in their own section.
| Option | Description | Default |
|--------|-------------|---------|
| `saddled` | Boolean | `false` |
</details>



<details>
<summary><code>dropped_item</code></summary>

| Option | Description |
|--------|-------------|
| `material` | Case insensitive [Material](https://jasperlorelai.eu/paperdocs/org/bukkit/Material.html#enum-constant-summary) |
| `will-age` | Boolean |
| `pickup-delay` | Integer |
| `can-mob-pickup` | Boolean |
| `can-player-pickup` | Boolean |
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
| `size` | Integer | `0` |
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
| `color` | [DyeColor](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |  |
</details>



<details>
<summary><code>sheep</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `sheared` | Boolean | `false` |
| `color` | [DyeColor](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |  |
</details>



<details>
<summary><code>skeleton</code></summary>

| Option | Description | Default |
|:-------|:------------|:-------:|
| `should-burn-in-day` | Boolean | `false` |
</details>



<details>
<summary><code>wolf</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `anrgy` | Boolean | `false` |
| `color` | [DyeColor](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |  |
</details>



<details>
<summary><code>mushroom_cow</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/MushroomCow.Variant.html#enum-constant-summary) |
</details>



<details>
<summary><code>horse</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `saddled` | Boolean | `false` |
| `color` | [Horse Color](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Horse.Color.html#enum-constant-summary) |  |
| `style` | [Horse Style](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Horse.Style.html#enum-constant-summary) |  |
</details>



<details>
<summary><code>rabbit</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Rabbit Type](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Rabbit.Type.html#enum-constant-summary) |
</details>



<details>
<summary><code>llama</code></summary>

| Option | Description |
|--------|-------------|
| `color` | [Llama Color](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Llama.Color.html#enum-constant-summary) |
| `material` | Case insensitive [Material](https://jasperlorelai.eu/paperdocs/org/bukkit/Material.html#enum-constant-summary) as decor. |
</details>



<details>
<summary><code>parrot</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Parrot.Variant.html#enum-constant-summary) |
</details>



<details>
<summary><code>villager</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Villager Profession](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Villager.Profession.html#enum-constant-summary) |
</details>



<details>
<summary><code>phantom</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `size` | Integer | `0` |
| `should-burn-in-day` | Boolean | `false` |
</details>



<details>
<summary><code>pufferfish</code></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `size` | Integer | `0` |
</details>



<details>
<summary><code>tropical_fish</code></summary>

| Option | Description |
|--------|-------------|
| `color` | [Color](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |
| `pattern-color` | [Pattern Color](https://jasperlorelai.eu/paperdocs/org/bukkit/DyeColor.html#enum-constant-summary) |
| `type` | [Pattern](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/TropicalFish.Pattern.html#enum-constant-summary) |
</details>



<details>
<summary><code>cat</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Cat Type](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Cat.Type.html#enum-constant-summary) |
</details>



<details>
<summary><code>panda</code></summary>

| Option | Description |
|--------|-------------|
| `main-gene` | [Panda Gene](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Panda.Gene.html#enum-constant-summary) |
| `hidden-gene` | [Panda Gene](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Panda.Gene.html#enum-constant-summary) |
</details>



<details>
<summary><code>fox</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Fox Type](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Fox.Type.html#enum-constant-summary) |
</details>



<details>
<summary><code>axolotl</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Axolotl.Variant.html#enum-constant-summary) |
</details>



<details>
<summary><code>frog</code></summary>

| Option | Description |
|--------|-------------|
| `type` | [Variant](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Frog.Variant.html#enum-constant-summary) |
</details>



<details>
<summary><code>interaction</code></summary>

| Option | Description | Type |
|:-------|:------------|:----:|
| `interaction-height` | Float |
| `interaction-width` | Float |
| `responsive` | Sets if this interaction entity should trigger a response when interacted with. | Boolean |
</details>



<details>
<summary><code>zombie</code></summary>

| Option | Description | Default |
|:-------|:------------|:-------:|
| `should-burn-in-day` | Boolean | `false` |
</details>



<details>
<summary>
  <h1>Display Entities</h1>
</summary>

| Option | Description |
|--------|-------------|
| `transformation` | Config section with options from the [Transformation config](#transformation-config) below. |
| `teleport-duration` | Integer |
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
| `left-rotation` | Config section with options from the [Rotation Matrix config](#rotation-matrix-config) below. |
| `right-rotation` | Config section with options from the [Rotation Matrix config](#rotation-matrix-config) below. |
| `translation` | Either a string `"x,y,z"` or a config section with those keys. |
| `scale` | Either a string `"x,y,z"` or a config section with those keys. |


### Rotation Matrix config:

Either in:

* **Angle-axis form**:
This form uses a `angle` which has to be defined as a [radian value](https://en.wikipedia.org/wiki/Radian) and an `axis` defined as a [3D unit vector](https://en.wikipedia.org/wiki/Unit_vector).

| Option | Description |
|--------|-------------|
| `angle` | Float (Radian) |
| `axis` | Either a string `"x,y,z"` or a config section with those keys. |

* **Quaternion form**, which accepts either a string `"x,y,z,w"`, a config section with those keys, or a list with 4 items.
```yml
# Config
right-rotation: #or left-rotation
  x: #x
  y: #y
  z: #z
  w: #w
# List
left-rotation: #or right-rotation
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
| `item-display-transform` | [Item Display Transform](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/ItemDisplay.ItemDisplayTransform.html) |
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
| `alignment` | [Text Alignment](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/TextDisplay.TextAlignment.html#enum-constant-summary) |
</details>

</details>
