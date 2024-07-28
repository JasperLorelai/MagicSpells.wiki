# Description:

A registry of Minecraft objects (particles, potion effects, mob variants, etc.) that may be retrieved by a [Namespaced Key](https://minecraft.wiki/w/Resource_location) or by other sets of listed values.

- Registries that are not data-driven only support linked or listed vanilla values.

| Data-driven |
|:-----------:|
| ❌ |

- Data-driven registries can have their values extended by external sources such as modified server software (a PaperMC fork), other plugins, data packs, etc.

| Data-driven |
|:-----------:|
| ✅ since **X.Y.Z** version. |



---
# Table Of Contents:

Listed here:
- [Entity Type](#entity-type)
- [Potion Effect Type](#potion-effect-type)
- [Particle](#particle)
- [Block Tags](#block-tags)
- [Entity Tags](#entity-tags)



---
## Entity Type:

| Data-driven |
|:-----------:|
| ❌ |

[Spigot's entity type](https://jasperlorelai.eu/paperdocs/org/bukkit/entity/EntityType.html#enum-constant-summary) or [Vanilla entity resource location](https://minecraft.wiki/w/Java_Edition_data_values/Entities) entity type. It's case-insensitive and underscores are optional - words can be connected.



---
## Potion Effect Type:

| Data-driven |
|:-----------:|
| ❌ |

Case-insensitive [Spigot's potion type](https://jasperlorelai.eu/paperdocs/org/bukkit/potion/PotionEffectType.html#field-summary) or [Vanilla potion resource location](https://minecraft.wiki/w/Java_Edition_data_values/Effects).



---
## Particle:

| Data-driven |
|:-----------:|
| ❌ |

Case-insensitive [Spigot's particle type](https://jasperlorelai.eu/paperdocs/org/bukkit/Particle.html#enum-constant-summary) or [Vanilla particle type resource location](https://minecraft.wiki/w/Particles_(Java_Edition)#Types_of_particles).



---
## Block Tags:

| Data-driven |
|:-----------:|
| ✅ |

A [Namespaced Key](https://minecraft.wiki/w/Resource_location) where in vanilla the provided values are [Vanilla block tag](https://minecraft.wiki/w/Tag#Block_tags_2) with or without the `minecraft` namespace, or one of Paper's custom material tags, the format for which should be `paper:<field>_settag`, where `<field>` should be a lowercase element from their [MaterialTags](https://jasperlorelai.eu/paperdocs/com/destroystokyo/paper/MaterialTags.html#field-summary) (e.g. `paper:armor_settag`) class.



---
## Entity Tags:

| Data-driven |
|:-----------:|
| ✅ |

A [Namespaced Key](https://minecraft.wiki/w/Resource_location) where in vanilla the provided values are [Vanilla entity type tags](https://minecraft.wiki/w/Tag#Entity_type_tags_2) with or without the `minecraft` namespace, or one of Paper's custom entity tags, the format for which should be `paper:<field>_settag`, where `<field>` should be a lowercase element from their [EntityTags](https://jasperlorelai.eu/paperdocs/io/papermc/paper/tag/EntityTags.html#field-summary) (e.g. `paper:horses_settag`) class.
