# Description:

A registry of Minecraft objects (particles, potion effects, mob variants, etc.) that may be retrieved by a [Namespaced Key](https://minecraft.wiki/w/Resource_location) or by other sets of listed values.

- Registries that are not data-driven only support linked or listed vanilla values. **Note that the `minecraft` namespace is optional (e.g. `minecraft:cat` -> `cat`).**

| Data-driven |
|:-----------:|
| ❌ |

- Data-driven registries can have their values extended by external sources such as modified server software (a PaperMC fork), other plugins, data packs, etc.

| Data-driven |
|:-----------:|
| ✅ since **X.Y.Z** version. |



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

In Vanilla the provided values are [Block tags](https://minecraft.wiki/w/Tag#Block_tags_2) or one of Paper's custom material tags, the format for which should be `paper:<field>_settag`, where `<field>` should be a lowercase element from their [MaterialTags](https://jasperlorelai.eu/paperdocs/com/destroystokyo/paper/MaterialTags.html#field-summary) (e.g. `paper:armor_settag`) class.



---
## Entity Tags:

| Data-driven |
|:-----------:|
| ✅ |

In Vanilla the provided values are [Entity Type tags](https://minecraft.wiki/w/Tag#Entity_type_tags_2) or one of Paper's custom entity tags, the format for which should be `paper:<field>_settag`, where `<field>` should be a lowercase element from their [EntityTags](https://jasperlorelai.eu/paperdocs/io/papermc/paper/tag/EntityTags.html#field-summary) (e.g. `paper:horses_settag`) class.



---
## Cat Variants:

| Data-driven |
|:-----------:|
| ❌ |

In Vanilla the provided values are [Cat Variants](https://minecraft.wiki/w/Cat/DV).



---
## Frog Variants:

| Data-driven |
|:-----------:|
| ❌ |

In Vanilla the provided values are [Frog Variants](https://minecraft.wiki/w/Frog/DV).



---
## Wolf Variants:

| Data-driven |
|:-----------:|
| ✅ |

In Vanilla the provided values are [Wolf Variants](https://minecraft.wiki/w/Wolf#Variants).



---
## Villager Types:

| Data-driven |
|:-----------:|
| ❌ |

In Vanilla the provided values are [Villager Types](https://minecraft.wiki/w/Villager/DV).



---
## Villager Professions:

| Data-driven |
|:-----------:|
| ❌ |

In Vanilla the provided values are [Villager Professions](https://minecraft.wiki/w/Villager/DV2).



---
## Banner Patterns:

| Data-driven |
|:-----------:|
| ✅ since `4.0 Beta 16` |

In Vanilla the provided values are [Banner Pattern](https://minecraft.wiki/w/Banner/Patterns) "codes" or "resource locations".



---
## Enchantments:

| Data-driven |
|:-----------:|
| ✅ since `4.0 Beta 16` |

In Vanilla the provided values are [Enchantments](https://minecraft.wiki/w/Java_Edition_data_values#Enchantments).



---
## Attributes:

| Data-driven |
|:-----------:|
| ✅ since `4.0 Beta 16` |

Case-insensitive [Spigot's attribute name](https://jasperlorelai.eu/paperdocs/org/bukkit/attribute/Attribute.html#enum-constant-summary) or [Vanilla attribute resource location](https://minecraft.wiki/w/Attribute#Attributes).



---
<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2><i>Magic without writing Java</i></h2>
    <h6><i>This is just some padding so that the header linking experience is better.</i></h6>
    <br>
    <img src="https://files.jasperlorelai.eu/magicspells/images/readme_icon.png" alt="MagicSpells Icon">
    <hr>
</div>