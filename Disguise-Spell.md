# Disguise Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/ext/DisguiseSpell.java)

## Targeting:
This spell can be casted by/on all living entities.

## Description:
This spell disguises the entity disguise as another entity.
**LibsDisguises is required for this spell!**

## Uses:
Buff spell doesn't have **Uses**.

## Configuration:
| Option | Description | Default Value |
|---|---|---|
| `player-name` | player name if the disguise entity is a player | "" |
| `skin-name` | skin name if the disguise entity is a player | player-name |
| `data` | data used for disguises | 0 |
| `burning` | Should the disguised entity burn? | false |
| `glowing` | Should the disguised entity glow? | false |
| `disguise` | EntityData config section, learn more about [EntityData](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#entity-data-configuration) | - |

## Example:
```yaml
Disguise:
    spell-class: ".buff.ext.DisguiseSpell"
    name: "Disguise"
    toggle: true
    disguise:
        entity: tropical_fish
        type: clayfish
        color: red
        pattern-color: blue
```
