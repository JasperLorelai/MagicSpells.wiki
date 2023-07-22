[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/EntityEditSpell.java)

# Description:

Targeted entity spell: You can edit the entity's attributes using this spell.



# Configuration:

| Option | Description | Default Value |
|--------|-------------|---------------|
| `attributes` | A list of strings representing attributes. Format: `<attribute> <value> [operation]`. Attributes can be any case, and are as listed [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html). Operations can also be any case, are as listed [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/AttributeModifier.Operation.html), and are by default `add_number`. | `null` |
| `toggle` | Toggles the applied modification. | `false` |



# Example:

```yml
speed:
    spell-class: ".targeted.EntityEditSpell"
    always-granted: true
    cast-item: stick
    toggle: false
    attributes:
      - generic_movement_speed 1 add_number
```
