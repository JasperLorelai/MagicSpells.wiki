[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/command/ForgetSpell.java)

```yml
spell-class: ".command.ForgetSpell"
```



# Description:

This spell removes spells from a player. You can pass a player and the spell to remove using [the cast command](Commands#ms-cast-self-spell--ppower-spellargs) or [subspell `args`](Cast-arguments#args). If `allow-self-forget` is true, the only argument passed should be the spell to forget or `*` for all spells. If it's false, and the player has the `magicspells.advanced.forget` permission, then the first argument should be a player name, and the second should be a spell or `*` for all spells.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `allow-self-forget` | If this is true the passed spell cast argument should be a spell or `*` for all spells. Otherwise, if the player has the `magicspells.advanced.forget` permission, the first argument should be a player name and the second should be a spell or `*` for all spells. | Boolean | `false` |
| `str-usage` |  | [Rich Text](Expression#rich-text) | `"Usage: /cast forget <target> <spell>"` |
| `str-no-spell` |  | [Rich Text](Expression#rich-text) | `"You do not know a spell by that name."` |
| `str-no-target` |  | [Rich Text](Expression#rich-text) | `"No such player."` |
| `str-reset-self` |  | [Rich Text](Expression#rich-text) | `"You have forgotten all of your spells."` |
| `str-doesnt-know` |  | [Rich Text](Expression#rich-text) | `"That person does not know that spell."` |
| `str-cast-target` |  | [Rich Text](Expression#rich-text) | `"%a has made you forget the %s spell."` |
| `str-reset-target` |  | [Rich Text](Expression#rich-text) | `"You have reset %t's spellbook."` |
| `str-cast-self-target` |  | [Rich Text](Expression#rich-text) | `"You have forgotten the %s spell."` |


## Additional Placeholders:

* `str-cast-self/target`:
    - `%s`: Spell name.
