**Description:** Manages scoreboard tags of the targeted entity.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/TagEntitySpell.java)

### Configuration:
| Option | Description | Variable Type | Default Value |
|---|---|---|---|
| `tag` | Defines the tag name. Supports variable replacement (of caster's variables). | String | "" |
| `operation` | Valid operations: `add` (or `insert`), `remove` (or `take`), and `clear`. | String | add |