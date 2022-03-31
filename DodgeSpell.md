# Dodge Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/DodgeSpell.java)

## Targeting:
This spell can be casted by/on all living entities.

## Description:
Buff spell that makes the entity dodge incoming [ParticleProjectile](https://github.com/TheComputerGeek2/MagicSpells/wiki/Particle-Projectile-Spell) spells.

## Uses:
Buff spell **Uses** increment whenever the entity dodges a projectile.

## Configuration:
| Option | Description | Default Value |
|---|---|---|
| `distance` | Distance away from the projectile where the player will be teleported. | 2 |
| `spell-before-dodge` | Spell to be casted at the caster location before the dodge. | "" |
| `spell-after-dodge` | Spell to be casted at the caster location after the dodge. | "" |
| `spells` | A list of spells to be affected by this spell. If this is empty, it will affect all spells. | null |
| `denied-spells` | A list of spells that will not be affected by this spell. | null |
| `spell-tags` | Any spell with a tag in this list will be affected by this spell. For more information about tags, check [the general configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration) | null |
| `denied-spell-tags` | Any spell with a tag in this list will not be affected by this spell. For more information about tags, check [the general configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration) | null |

## Example:
```yaml
dodge:
    spell-class: ".buff.DodgeSpell"
    toggle: true
    duration: 20
    distance: 2
    spells:
        - particleProjectileSpellName
```
