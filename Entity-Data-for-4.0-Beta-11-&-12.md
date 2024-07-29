# Description:

Entity data is a configuration section with data needed to summon an entity.



# Configuration:

| Option | Description |
|--------|-------------|
| `entity` | String with a case insensitive [Entity Type](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/EntityType.html#enum-constant-summary). |
| `relative-offset` | [Vector](Other-Data-Types#vector) |
| `baby` | `true` or `false`, applicable to [Ageable](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/class-use/Ageable.html#org.bukkit.entity) entities. |


## Entity Specific Configuration:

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
| `material` | Case insensitive [Material](https://jasperlorelai.eu/paperdocs/org/bukkit/Material.html#enum-constant-summary) |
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
<summary><h3><code>donkey</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `saddled` | Boolean | `false` |
</details>



<details>
<summary><h3><code>mule</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `saddled` | Boolean | `false` |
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
| `size` | Integer | 0 |
</details>



<details>
<summary><h3><code>enderman</code></h3></summary>

| Option | Description |
|--------|-------------|
| `material` | Case insensitive [Material](https://jasperlorelai.eu/paperdocs/org/bukkit/Material.html#enum-constant-summary) |
</details>



<details>
<summary><h3><code>pig</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `saddled` | Boolean | `false` |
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
| `tamed` | Boolean | `false` |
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
| `saddled` | Boolean | `saddled` |
| `chested` | Boolean | `false` |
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

| Option | Description | Default |
|--------|-------------|---------|
| `color` | [Llama Color](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/Llama.Color.html#enum-constant-summary) |
| `material` | Case insensitive [Material](https://jasperlorelai.eu/paperdocs/org/bukkit/Material.html#enum-constant-summary) |  |
| `saddled` | Boolean | `false` |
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
| `size` | Integer | 0 |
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
<summary><h3><code>trader_llama</code></h3></summary>

| Option | Description | Default |
|--------|-------------|---------|
| `saddled` | Boolean | `false` |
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
