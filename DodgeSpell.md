[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/DodgeSpell.java)

```yml
spell-class: ".buff.DodgeSpell"
```



# [Spell Effect Positions](Spell-Effects#effect-positions):

* `delayed` - Plays the effect at the teleport location.
* `special` - Plays the effect at the caster's location when they doge a projectile.



# Targeting:

This spell can be cast by/on all living entities.



# Description:

A buff spell that makes the entity dodge an incoming <code>[ParticleProjectileSpell](ParticleProjectileSpell)</code> by teleportation.



# Buff Uses:

Buff spell [Uses](Buff-Spell#uses) increment whenever the entity dodges a projectile.



# Configuration:

* This spell supports [Spell Filter](Spell-Filter#config) options.
* **Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `distance` | Distance away from the projectile where the player will be teleported. | Double | `2` | `true` |
| `constant-distance` | **Since 4.0 Beta 13** Defines expression evaluation behaviour. | Boolean | `true` | `true` |
| `spell-before-dodge` | [Sub-spell](Spell-chaining#sub-spells) to be cast at the caster location before the dodge. | String |  | `false` |
| `spell-after-dodge` | [Sub-spell](Spell-chaining#sub-spells) to be cast at the caster location after the dodge. | String |  | `false` |



# Example:

```yml
dodge:
    spell-class: ".buff.DodgeSpell"
    toggle: true
    duration: 20
    distance: 2
    spells:
        - particleProjectileSpellName
```
