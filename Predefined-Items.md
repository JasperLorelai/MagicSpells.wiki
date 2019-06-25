# Predefined Items
In the general.yml file, you can pre-define item types with the predefined-items option. This allows you to use the same item in multiple places throughout the plugin's configuration without needing to define it every time. You can also have predefined items. in the individual spell files (spell*.yml). 

**Configuration Options**:

| Option | Description |
| ------------- | ------------- |
| type | The type of item. This can be an item id number, or an item name as defined by Bukkit. You can also use a colon to specify a data/durability value. If you specify a data/durability value, put the entire type in quotes (see examples) |
| name | The display name for the item |
| lore | The lore (tooltip) for the item, in list format |
| enchants | A list of enchantments for the item. This is in the format "<ench> <lvl>", where <ench> is either an enchantment name as defined by Bukkit or an id number, and <lvl> is the level number for the enchantment |
| unbreakable | The item will be unbreakable if this is true |
| color | The color of armor, for leather armor. Must be a hex color |
| potioneffects | Additional potion effects for potion items. This is in the format "<effect> <lvl> <duration>", where <effect> is the potion effect id, <lvl> is the level of the potion effect, and <duration> is the duration of the effect, in server ticks |
| attributes | Some attributes to apply to the item. This is in the format “name: <attribute> <value> [operation]”, where operation is either: add (default), multiply (percent), or addpercent. See the chestplate example below |
| skullowner | The owner name for skulls |
| title | The title for written books |
| author | The author name for written books |
| pages | A list of pages for written books |

**Example:**
```yaml
predefined-items:
    sun_sword:
        type: "gold_sword"
        name: "&6Sun Sword"
        lore:
          - "&eIt &6glows &ewith the"
          - "&epower of the sun."
    sun_helm:
        type: "leather_helmet"
        name: "&6Sun Helm"
        enchants:
          - "fire_protection 1"
        lore:
          - "&eThe power of the &6sun"
          - "&eprotects you from &cfire&e."
        color: "FFFF55"
    sun_chestplate:
        type: "gold_chestplate"
        name: "&6Sun Chestplate"
        lore:
          - "&eThe power of the &6sun"
          - "&egives you extra &chealth&e."
        attributes:
            attr1: "generic.maxHealth 10 add"
    sun_potion:
        type: "373:8227"
        name: "&6Sun Potion"
        lore:
          - "&eThe sun's power gives you"
          - "&eprotection from &cfire"
          - "&eand vision during the &8night&e."
        potioneffects:
          - "12 0 600"
          - "16 0 600"
    rule_book:
        type: "written_book"
        title: "&4Rule Book"
        author: "&cAdmin"
        pages:
          - Read the rules, they are important.
          - This is page two. It has more rules on it.
          - |
            This is page three.
            It has multiple lines.            
            
            Here's another line.
```


Predefined items can also be used as costs for certain spells and cast items as well. Do note that this will not work if the durability of the item is changed from what its original definition. 

```yaml
predefined-items:
    ManaCrystal:
        type: "351:12"
        name: "&bMana Crystal"
        lore:
          - "&7Required when casting magic"
    MagicWand:
        type: "369"
        name: "&cMagical &6Wand"
        lore:
          - "&7right click to cast magic"

SpeedMagic:
    spell-class: ".targeted.PotionEffectSpell"
    right-click-cast-item: MagicWand
    type: 1
    strength: 1
    duration: 200
    targeted: false
    cost:
        - ManaCrystal 1
```




