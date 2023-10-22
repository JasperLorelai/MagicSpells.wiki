[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/FlySpell.java)

```yml
spell-class: ".targeted.FlySpell"
```

# Description:

A targeted spell that sets the player's flying state.

# Configuration:

| Option | Description | Default Value |
|---|---|---|
| `target-state` | Target state (on/off/toggle). | toggle |
| `set-flying` | **Since Beta 13.** Sets the target in flight state. When false, it will just allow the target to fly on demand. | false |

# Example:

```yaml
fly:
    spell-class: ".targeted.FlySpell"
    target-state: toggle
    target-self: true
```
