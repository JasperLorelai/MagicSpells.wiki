[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/CaptureSpell.java)

```yml
spell-class: ".targeted.CaptureSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that allows the caster to capture a mob and a Mob Egg is dropped in its place



# Configuration:

**Since Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `item-name` | The name of the spawned item. Use `%name%` to fill in the entity's name from the `entity-names` option in `general.yml`. | [Rich Text](Expression#rich-text) |  |
| `item-lore` | The lore (tooltip) of the spawned item. Use `%name%` to fill in the entity's name from the `entity-names` option in `general.yml`. | [Rich Text](Expression#rich-text) List |  |
| `gravity` | Whether gravity should be enabled | Boolean | `true` |
| `add-to-inventory` | Whether to add the egg to the caster's inventory rather than dropping it on the ground. | Boolean | `false` |
| `power-affects-quantity` | Whether the Spell Power can affect the quantity of eggs dropped. | Boolean | `true` |



# Example:

```yml
capture:
    spell-class: ".targeted.CaptureSpell"
    range: 100
    item-name: "&6Mob Egg"
    can-target: animals
    add-to-inventory: true
```
