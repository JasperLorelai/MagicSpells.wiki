[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/command/ListSpell.java)

```yml
spell-class: ".command.ListSpell"
```



# Description:

This spell lists the player's known spells, which may be filtered with options. If the caster has the `magicspells.advanced.list` permission (none by default), they may pass a player whose spells would be listed using [the cast command](Commands#ms-cast-self) or [subspell `args`](Cast-arguments#args).



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Type | Default | Supports expressions |
|:-------|:----:|:-------:|:--------------------:|
| `spells-to-hide` | String List |  | `false` |
| `reload-granted-spells` | Boolean | `true` | `true` |
| `only-show-castable-spells` | Boolean | `false` | `true` |
| `str-prefix` | [Rich Text](Expression#rich-text) | `"Known spells:"` | `true` |
| `str-no-spells` | [Rich Text](Expression#rich-text) | `"You do not know any spells."` | `true` |
| `filter` | [Spell Filter Config](Spell-Filter#config) and, **since 4.0 Beta 17**, [Spell Filter String](Spell-Filter#string) |  | `false` |
