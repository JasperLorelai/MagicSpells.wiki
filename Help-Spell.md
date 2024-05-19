[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/command/HelpSpell.java)

```yml
spell-class: ".command.HelpSpell"
```



# Description:

Displays cast information of the passed spell through [the cast command](Commands#ms-cast-self-spell--ppower-spellargs) or [subspell `args`](Cast-arguments#args)..



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Type | Default |
|:-------|:----:|:-------:|
| `require-known-spell` | Boolean | `true` |
| `str-usage` | [Rich Text](Expression#rich-text) | `"Usage: /cast help <spell>"` |
| `str-no-spell` | [Rich Text](Expression#rich-text) | `"You do not know a spell by that name."` |
| `str-desc-line` | [Rich Text](Expression#rich-text) | `"%s - %d"` |
| `str-cost-line` | [Rich Text](Expression#rich-text) | `"Cost: %c"` |


## Additional Placeholders:

* `str-desc-line`:
    - `%s`: Spell name.
    - `%d`: Spell `description`.
* `str-cost-line`:
    - `%c`: Spell's `str-cost`.
