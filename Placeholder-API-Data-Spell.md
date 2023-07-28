[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ext/PlaceholderAPIDataSpell.java)

```yml
spell-class: ".targeted.ext.PlaceholderAPIDataSpell"
```

[list of placeholders]: https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders

# Description:

Requires [PlaceholderAPI](https://placeholderapi.com/) plugin. When used it will save the value of any placeholder supported by the PlaceholderAPI plugin to a playerstring type variable. Most up-to-date [list of placeholders].

# Options:

| Options | Description |
|---|---|
| `variable-name` | Variable of playerstring type to save the placeholder value to. |
| `placeholderapi-template` | The placeholder to save to the [`playerstring` variable](https://github.cm/TheComputerGeek2/MagicSpells/wiki/Variables#playerstring-type). This supports bracket placeholders and variable replacement. [List of placeholders]. |

# Examples:

```yaml
# Requires the Server PlaceholderAPI expansion.
# Type /tps to use.
variables:
    String:
        type: playerstring

tps:
    spell-class: ".targeted.ext.PlaceholderAPIDataSpell"
    incantations: ["/tps"]
    target-self: true
    variable-name: String
    placeholderapi-template: "%server_tps%"
    str-cast-self: "TPS&f: &b%var:String%"
```
