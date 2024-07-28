# Description:

Custom recipes can be defined in the `general.yml` file or any spell file. The main configuration looks like this:
```yml
recipes:
  randomKey:
    # (Recipe configuration section)
    # type:
    # . . .
```



# Configuration:

| Option | Description |
|--------|-------------|
| `type` | See [Recipe types below](#recipe-types). |
| `group` | A string. This can be used to group recipes in the Recipe Book. For example, all dye recipes are grouped. |
| `result` | [[Magic Item String]] or [[Magic Item Config]] |
| `quantity` | Quantity of the result. |
| `namespace-key` | This [namespaced key](https://minecraft.wiki/w/Resource_location) makes the recipe unique from all other recipes. You can only specify the key as the namespace is always `magicspells`. |


## Recipe types:

* `shaped`:

| Option | Description |
|--------|-------------|
| `category` | **Since 4.0 Beta 14.** [Category](https://jasperlorelai.eu/paperdocs/org/bukkit/inventory/recipe/CraftingBookCategory.html#enum-constant-summary) |
| `shape` | Recipe shape is a string list. It should have 3 string elements, every 3 characters long. It's representing a 3x3 shape. Take a look below for an example. |
| `ingredients ` | Map of the ingredients. Key-value pair, where the key is a shape character, and the value is a [Recipe Choice](#recipe-choice). Unmapped characters usually represent air. |

Example:
```yml
shape:
  - "I#I"
  - "III"
  - "III"
ingredients:
  I: iron_ingot
```


* `shapeless`:

| Option | Description |
|--------|-------------|
| `category` | **Since 4.0 Beta 14.** [Category](https://jasperlorelai.eu/paperdocs/org/bukkit/inventory/recipe/CraftingBookCategory.html#enum-constant-summary) |
| `ingredients` | Map of the ingredients. Key-value pair, where the key is ignored, and the value is a [Recipe Choice](#recipe-choice). |

Example:
```yml
type: shapeless
result: written_book
ingredients:
  1: book
  2: inc_sac
  three: feather
```


* `stonecutter`:

| Option | Description |
|--------|-------------|
| `ingredient` | [Recipe Choice](#recipe-choice) |


* `smithing`:

| Option | Description |
|--------|-------------|
| `base` | [Recipe Choice](#recipe-choice) |
| `template` | **Since 4.0 Beta 13, and MC 1.20.** [Recipe Choice](#recipe-choice) |
| `addition` | [Recipe Choice](#recipe-choice) |
| `copyNbt` | **Since 4.0 Beta 13.** `true` by default. Defines whether to copy the NBT from the `base` item to the `result`. |


* Cooking recipes - recipe `type` for these may be: `blasting`, `campfire`, `furnace`, or `smoking`.

| Option | Description |
|--------|-------------|
| `category` | **Since 4.0 Beta 14.** [Category](https://jasperlorelai.eu/paperdocs/org/bukkit/inventory/recipe/CookingBookCategory.html#enum-constant-summary) |
| `ingredient` | [Recipe Choice](#recipe-choice) |
| `experience` | Number (double) of experience points to reward. |
| `cooking-time` | Server ticks duration. |



---
# Recipe Choice:

> [!WARNING]
> Before 4.0 Beta 13, a "Recipe Choice" could only be a material name.
> ```yml
> ingredient: stick
> ```
> Everything below this alert is only valid since 4.0 Beta 13.

Recipe Choice defines what items are allowed as ingredients for a recipe in a specific slot. It may either be [Material Tags](#material-tags) or specific [Items](#items).


## Material Tags:

You can find material tag names [here](https://jasperlorelai.eu/paperdocs/com/destroystokyo/paper/MaterialTags.html#field-summary).

### Singular:

```yml
ingredient: "tag:armor"
```


### List:

Example of a slot that accepts any armor piece. This is the same as the singular `armor` material tag.
```yml
ingredient:
- "tag:helmets"
- "tag:chestplates"
- "tag:leggings"
- "tag:boots"
```


## Items:

Accepts [[Magic Item String]] and [[Magic Item Config]].

### Singular:

Example:
```yml
# May be in config format:
ingredient:
  type: stick
  name: "<gold>Magic Twig"
# Or string format:
ingredient: 'stick{name: "<gold>Magic Twig"}'
```


### List:

An example of an ingredient may be a stick named "Magic Twig", **colored gold or red**.
```yml
type: stonecutter
# 
ingredient:
# Compact config format:
- {type: stick, name: "<gold>Magic Twig"}
# String format:
- 'stick{name: "<red>Magic Twig"}'
- ...
```
