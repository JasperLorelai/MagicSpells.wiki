# Item Serialize Spell

### Description:
Spell serialises the handheld item into an ItemStack object and saves it in YAML format as a magic item in `./plugins/MagicSpells/items/` (MagicSpells does not load these items, you have to move them to a spell file or `general.yml` just like any other [Magic Item](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items)).

Magic Items do support ItemStack objects in this format:
```yml
magic-items:
    item:
        data:
            # ItemStack
        # This is the serializer key
        type: external::spigot
```

### Configuration:
|      Option      |                                Description                                | Variable Type |     Default Value    |
|:----------------:|:-------------------------------------------------------------------------:|:-------------:|:--------------------:|
| `serializer-key` | Best leave this on the default value if you don't know what ti is.        |     String    | "`external::spigot`" |
|   `indentation`  | This is the indentation the ItemStack YAML object will be generated with. |    Integer    |           4          |



### Example:
```yml
item-serialise:
    spell-class: ".command.ItemSerializeSpell"
    always-granted: true
    incantations: ["/serialise","/serialize"]
    indentation: 2
    str-cast-self: "Item serialised."
```



### Extra Links:
* [Spell Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/command/ItemSerializeSpell.java)
* [More info about ItemStack Serialization](https://www.spigotmc.org/wiki/itemstack-serialization/)
* [Magic Items Wiki](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Items)