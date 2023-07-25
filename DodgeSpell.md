[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/DodgeSpell.java)

# Targeting:
This spell can be cast by/on all living entities.

# Description:
A buff spell that makes the entity dodge incoming [ParticleProjectile](https://github.com/TheComputerGeek2/MagicSpells/wiki/Particle-Projectile-Spell) spells.

# [Buff Uses:](Buff-Spell#uses)
Buff spell **Uses** increment whenever the entity dodges a projectile.

# Configuration:

| Option | Description | Default Value |
|---|---|---|
| `distance` | Distance away from the projectile where the player will be teleported. | 2 |
| `spell-before-dodge` | [Sub-spell](Spell-chaining#sub-spells) to be cast at the caster location before the dodge. | "" |
| `spell-after-dodge` | [Sub-spell](Spell-chaining#sub-spells) to be cast at the caster location after the dodge. | "" |
|| This spell supports [Spell Filter](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter) options. ||

# Example:
```yaml
dodge:
    spell-class: ".buff.DodgeSpell"
    toggle: true
    duration: 20
    distance: 2
    spells:
        - particleProjectileSpellName
```
