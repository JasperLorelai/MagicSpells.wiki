[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/FlySpell.java)

A targeted spell that sets player's flying state.

## Configuration:
| Option | Description | Default Value |
|---|---|---|
| `target-state` | Target state (on/off/toggle). | toggle |

## Example:
```yaml
fly:
    spell-class: ".targeted.FlySpell"
    range: 20
    target-state: toggle
    can-target: players
```