[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ext/PlaceholderAPIDataSpell.java)

```yml
spell-class: ".targeted.ext.PlaceholderAPIDataSpell"
```

[list of placeholders]: https://wiki.placeholderapi.com/users/placeholder-list/minecraft/

> [!IMPORTANT]
> **Since 4.0 Beta 13** if you're using this spell to store a placeholder into a variable to then use it in a message or any other similar string like that, you can instead use the [`%papi` MS placeholder](Expression#placeholders) directly.



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Requires [PlaceholderAPI](https://placeholderapi.com/) plugin. When used it will save the value of any placeholder supported by the PlaceholderAPI plugin to a `playerstring` type variable. Most up-to-date [list of placeholders].



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Options | Description | Type | Default | Supports expression |
|:--------|:------------|:----:|:-------:|:-------------------:|
| `variable-name` | Variable of playerstring type to save the placeholder value to. | String |  | `true` |
| `placeholderapi-template` | The placeholder to save to the [`playerstring` variable](Variables#variable-types). This supports bracket placeholders and variable replacement. [List of placeholders]. | String |  | Only the following placeholders: `%var`, `%castervar`, `%targetvar`, and `%playervar`. |
| `use-target-variables` | If `true` the spell uses the target's variables. If `false` it uses the caster’s variables. | Boolean | `true` | `true` |
| `set-target-variable` | If `true` the final value gets stored into the variable on the target. Otherwise, if `false` the value is stored on the caster's variable.  | Boolean | `false` | `true` |
| `set-target-placeholders` | Target of placeholders. If `true` it parses using the target’s placeholders. If `false` it uses the caster's. | Boolean | `true` | `true` |



# Example:

Requires the [Server PlaceholderAPI](https://api.extendedclip.com/expansions/server/) expansion. Run `/tps` to use.

```yml
variables:
    String:
        type: playerstring

tps:
    spell-class: ".targeted.ext.PlaceholderAPIDataSpell"
    always-granted: true
    incantations: ["/tps"]
    target-self: true
    variable-name: String
    placeholderapi-template: "%server_tps%"
    str-cast-self: "<dark_aqua>TPS<white>: <aqua>%var:String%"
```

> [!NOTE]
> **Since 4.0 Beta 13** you can instead do this:
```yml
tps:
    spell-class: ".instant.DummySpell"
    incantations: ["/tps"]
    always-granted: true
    str-cast-self: "<dark_aqua>TPS<white>: <aqua>%papi:server_tps%" 
```
