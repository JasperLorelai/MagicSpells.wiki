# Table Of Contents:

Types listed here:
- [Cast Items](#cast-items)
- [Namespaced Key](#namespaced-key)
- [Block Data](#block-data)
- [Attributes](#attributes)
- [Reagents](#reagents)
- [Boolean State](#boolean-state)
- [Entity Type](#entity-type)
- [Potion Effect Type](#potion-effect-type)
- [Projectile Types](#projectile-types)
- [Block Tags](#block-tags)
- [Entity Tags](#entity-tags)
- [Particle](#particle)
- [Color](#color)
- [ARGB Color](#argb-color)
- [Angle](#angle)
- [Vector](#vector)



---
# Cast Items:

* Cast items are defined the same as a [[Magic Item String]].
* You can instead reference one of your predefined [[Magic Items]].
* You can control what properties of Cast Items are ignored globally with [general options](General-Configuration#cast-item-configuration).



---
# Namespaced Key:

This refers to [vanilla's resource location](https://minecraft.wiki/w/Resource_location).



---
# Block Data:

Block data is a pair of [Material](https://jasperlorelai.eu/paperdocs/org/bukkit/Material.html#enum-constant-summary) and its possible [block states](https://minecraft.wiki/w/Block_states). The material part is case insensitive, meaning it could be lowercase. Format:
```yml
material[state_1=value_1, state_2=value_2, ...]
```

## Examples:

```yml
block_without_state: "stone"
block_with_state: "quartz_stairs[waterlogged=true]"
```



---
# Attributes:

* A list of strings representing attribute modifications.
* Format: `<attribute> <value> [operation]`.
* Attributes can be any case and are as listed [here](https://jasperlorelai.eu/paperdocs/org/bukkit/attribute/Attribute.html#enum-constant-summary).
* Operations can also be any case, are as listed [here](https://jasperlorelai.eu/paperdocs/org/bukkit/attribute/AttributeModifier.Operation.html#enum-constant-summary), and are by default `add_number`.
* When defined on [[Magic Items]], you can also add a [`[slot]`](https://jasperlorelai.eu/paperdocs/org/bukkit/inventory/EquipmentSlot.html#enum-constant-summary) after `[operation]`, which by default applies the attribute modifier to all slot types.

## Example:

```yml
attributes:
    - generic_movement_speed 1 add_number
```



---
# Reagents:

* Costs represent a string list of reagents of the spell.
* Follows format: `<type> <data>`
* `type` can be: `health`, `mana`, `hunger`, `experience`, `levels`, `variable`, `durability`, or `money` (if Vault plugin is present).
* `data` for all types should be the quantity required (double value, 1 by default), except for `variable`, which should be the variable name before quantity. (e.g. `variable varName 10`)
* You can also require items as costs. Format for that is `<item> <quantity>`, where `item` should follow [[Magic Item String]] format, and quantity is 1 by default.



---
# Boolean State:

A boolean state may either be exclusively on, exclusively off, or toggling between either state. Use the following values for:
- **on**: `on`, `yes`, `true`, `enable`, or `enabled`
- **off**: `off`, `no`, `false`, `disable`, or `disabled`
- **toggle**: `toggle`, or `switch`



---
# Entity Type:

[Spigot's entity type](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/EntityType.html#enum-constant-summary) or [Vanilla entity resource location](https://minecraft.wiki/w/Java_Edition_data_values#Entities) entity type. It's case-insensitive and underscores are optional - words can be connected.



---
# Potion Effect Type:

Case-insensitive [Spigot's potion type](https://jasperlorelai.eu/paperdocs/org/bukkit/potion/PotionEffectType.html#field-summary) or [Vanilla potion resource location](https://minecraft.wiki/w/Java_Edition_data_values#Effects).



---
# Particle:

Case-insensitive [Spigot's particle name](https://jasperlorelai.eu/paperdocs/org/bukkit/Particle.html#enum-constant-summary), [Vanilla ID](https://minecraft.wiki/w/Particles#Types_of_particles), or any valid [Namespaced Key](#namespaced-key).



---
# Projectile Types:

One of:
- `arrow`
- `dragonfireball`
- `egg`
- `enderpearl`
- `fireball`
- `fishhook`
- `largefireball`
- `lingeringpotion`
- `llamaspit`
- `shulkerbullet`
- `smallfireball`
- `snowball`
- `spectralarrow`
- `splashpotion`
- `thrownexpbottle`
- `thrownpotion`
- `tippedarrow` (**Removed since 4.0 Beta 14.**)
- `trident`
- `witherskull`



---
# Block tags:

It may be a [Vanilla block tag](https://minecraft.wiki/w/Tag#Block_tags_2) with or without the `minecraft` [namespace](#namespaced-key) or one of Paper's custom material tags, the format for which should be `paper:<field>_settag`, where `<field>` should be a lowercase element from their [MaterialTags](https://jasperlorelai.eu/paperdocs/com/destroystokyo/paper/MaterialTags.html#field-summary) (e.g. `paper:armor_settag`) class.



---
# Entity tags:

It may be a [Vanilla entity type tag](https://minecraft.wiki/w/Tag#Entity_type_tags_2) with or without the `minecraft` [namespace](#namespaced-key) or one of Paper's custom entity tags, the format for which should be `paper:<field>_settag`, where `<field>` should be a lowercase element from their [EntityTags](https://jasperlorelai.eu/paperdocs/io/papermc/paper/tag/EntityTags.html#field-summary) (e.g. `paper:horses_settag`) class.



---
# Color:

You can find a [color picker tool here](https://g.co/kgs/fvnExM). May be in formats:

## String:

Hex number, from `000000` to `ffffff` (Red, Green, Blue). May be optionally prefixed with `#`.
```yml
color_1: c0ffee
# Must be in quotes if it starts with # because it'll otherwise be a YAML comment.
color_2: #ff0000 
```


## Config:

Each component may be in the range `[0, 255]`.

```yml
color:
  red: 0
  green: 0
  blue: 0 
```



---
# ARGB Color:

Very similar to [Color](#color), with an additional Alpha channel specifying color opacity. Add it to the existing Color format like so:
- String: Two hexadecimal digits before the "RGB" section of a color. (E.g. `#c0ffee` -> `#ffc0ffee`, where `ff` is `255` decimal, or `100%` opacity)
- Config: Additional `alpha` value in range `[0, 255]` which equates to `0-100%`.



---
# Angle:

An angle value which is used for pitch and yaw. It optionally supports starting with a `~` to specify a relative angle and its value may be an [expression](Expression#function).



---
# Vector:

Defines a 3D vector (x, y, z). **Config** and **List** formats support dynamic values through [expressions](Expression#function). Formats:

## String:

```yml
vector: "0,1,3" # "x,y,z"
```


## Config:

```yml
vector:
  x: 10
  y: 4
  z: 6
```


## List:

```yml
vector_expanded:
  - 1
  - 4
  - 3
vector_compact: [1, 4, 3]
```
