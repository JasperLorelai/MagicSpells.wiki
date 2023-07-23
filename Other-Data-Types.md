# Block Data:

Block data is a pair of [Material](https://jd.papermc.io/paper/1.20/org/bukkit/Material.html) and its possible [block states](https://minecraft.fandom.com/wiki/Block_states). The material part is case insensitive, meaning it could be lowercase. Format:
```yml
material[state_1=value_1, state_2=value_2, ...]
```

## Examples:

```yml
# without state
block: "stone"
# with state
block: "quartz_stairs[waterlogged=true]"
```



---
# Attributes:

* A list of strings representing attribute modifications.
* Format: `<attribute> <value> [operation]`.
* Attributes can be any case and are as listed [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html).
* Operations can also be any case, are as listed [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/AttributeModifier.Operation.html), and are by default `add_number`.
* When defined on [[Magic Items]], you can also add a [`[slot]`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/EquipmentSlot.html) after `[operation]`, which by default applies the attribute modifier to all slot types.

## Example:

```yml
attributes:
    - generic_movement_speed 1 add_number
```



---
# Projectile types:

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
- `tippedarrow`
- `trident`
- `witherskull`
