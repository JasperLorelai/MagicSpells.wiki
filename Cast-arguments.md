When a spell is casted by another spell, then it's called a **subspell**.
```yml
spells:
    - subSpell
spell: subSpell
```
Subspells have cast arguments which control how they are casted.
```yml
subSpell(key1=value1; key2=value2)
```
### List of cast arguments:
- `mode` :
    * `full` or `f` - Casts like a main spell, like the first spell in a cast chain.
    * `hard` or `h` - Same as `full`, but even if the main spell casting the subspell had targets, the subspell casted in `hard` mode is casted without targets, looking for targets on the line of sight instead.
    * `partial` or `p` - **Default subspell cast mode.** Casted without setting cooldown, removing reagents, adding experience, displaying cast time, or sending `str-<type>` messages.
    * `direct` or `d` - No plugin, spell, or such is notified that the subspell was casted to trigger their own logic otherwise. No [general spell processing](Spell-Configuration#general-spell-options) is done. The subspell's `spell-class` effect is executed directly. 
- `power` - **Default: 1.** With how much spell power should the spell be casted?
- `delay` - Delay in server ticks after which to cast the spell.
- `chance` - Chance for the spell to cast, 0-100.

### Example:
Every subspell casted without specified cast arguments is casted with these default cast arguments.
```yml
subSpell(mode=partial; power=1; delay=-1; chance=-1)
```
