# Item Serialize Spell

### Description:
Spell serialises the hand held item into an ItemStack object and saves it in yaml format as a predefined item in `./plugins/MagicSpells/items/` (MagicSpells does not load this items, you have to move them to a spell file or `general.yml` just like any other [Predefined Item](https://github.com/TheComputerGeek2/MagicSpells/wiki/Predefined-Items)).

Predefined Items do support ItemStack objects in this format:
```yml
predefined-items:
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
|   `indentation`  | This is the indentation the ItemStack yaml object will be generated with. |    Integer    |           4          |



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
* [Spell Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spells/command/ItemSerializeSpell.java)
* [More info about ItemStack Serialization](https://www.spigotmc.org/wiki/itemstack-serialization/)
* [Predefined Items Wiki](https://github.com/TheComputerGeek2/MagicSpells/wiki/Predefined-Items)