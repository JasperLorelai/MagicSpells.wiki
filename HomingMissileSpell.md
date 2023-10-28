[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/HomingMissileSpell.java)

```yml
spell-class: ".targeted.HomingMissileSpell"
```

# Description:

A targeted spell that shoots a homing missile made of particles or other effects.

# Configuration:

| Option | Description | Variable Type | Default Value |
|---|---|---|---|
| `homing-modifiers` | [[Modifiers]] for the missile, if the modifier checks won't pass, the missile will stop flying. | String List | null |
| `relative-offset` | Relative offset applied at the start location. | String | "0,0.6,0" |
| `target-relative-offset` | Relative offset applied at the target location. | String | "0,0.6,0" |
| `hit-ground` | Whether the missile should trigger the spell upon running into the ground. | Boolean | false |
| `hit-air-during` | Whether the missile should trigger the spell all the way it travels. | Boolean | false |
| `stop-on-hit-ground` | Whether the missile should stop upon hitting the ground. If this is false, it will pass through the ground and will not stop unless `max-duration` is set. | Boolean | false |
| `stop-on-modifier-fail` | Whether the missile should disappear if `homing-modifiers` will fail | Boolean | true |
| `hit-air-after-duration` | Whether the missile should trigger the spell if it reaches `max-duration` without hitting anything. | Boolean | false |
| `spell` | The default [sub-spell](Spell-chaining#sub-spells) to cast on hit. Must be a targeted spell that can hit the ground or an entity, depending on how the options above are set up. | String | "" |
| `spell-on-hit-air` | [Sub-spell](Spell-chaining#sub-spells) to cast during the missile flight duration. Must be a targeted spell that can hit the ground or an entity, depending on how the options above are set up. (requires `hit-air-during` and `spell-interval`) | String | "" |
| `spell-on-hit-ground` | [Sub-spell](Spell-chaining#sub-spells) to cast when the missile hits ground. Must be a targeted spell that can hit the ground, depending on how the options above are set up. (requires `hit-ground`) | String | "" |
| `spell-on-modifier-fail` | [Sub-spell](Spell-chaining#sub-spells) to cast when the missile's modifier list fails. Must be a targeted spell that can hit the ground, depending on how the options above are set up. (requires `homing-modifiers`) | String | "" |
| `spell-on-entity-location` | [Sub-spell](Spell-chaining#sub-spells) to cast when the missile hits a target. Must be a targeted spell that can hit the ground. | String | "" |
| `spell-after-duration` | [Sub-spell](Spell-chaining#sub-spells) to cast when the missile reaches its `max-duration`. Must be a targeted spell that can hit the ground, depending on how the options above are set up. (requires `hit-air-after-duration`) | String | "" |
| `max-duration` | The maximum duration this missile is allowed to exist. (in seconds) | Double | 20 |
| `y-offset` | Modifies the start y offset. (overrides `relative-offset`) | Float | 0.6 |
| `hit-radius` | How far from the center of the missile to look for entities to hit. | Float | 1.5 |
| `vertical-hit-radius` | How far vertically from the center of the missile to look for entities to hit. | Float | 1.5 |
| `projectile-inertia` | Missile's inertia. | Float | 1.5 |
| `projectile-velocity` | How fast the missile moves, roughly in blocks per second. | Float | 5 |
| `tick-interval` | How often to play the particle effect and check hitboxes (in ticks) | Integer | 2 |
| `spell-interval` | Used with the `hit-air-during` option, casts the `spell-on-hit-air` each defined ticks | Integer | 20 |
| `special-effect-interval` | How often to play the particle effects (in ticks) | Integer | 2 |
| `intermediate-special-effect-locations` | How often to play the particle effects between travelled locations (in ticks) | Integer | 0 |
| `projectile-horiz-offset` | **Since Beta 14.** An offset of the direction the projectile initially moves in degrees | Float | 0 |
| `projectile-vert-offset` | **Since Beta 14.** An offset of the direction the projectile initially moves vertically in tangent values. | Float | 0 |
| `projectile-horiz-spread` | **Since Beta 14.** Effectively the opposite of horizontal accuracy. A higher number means less accuracy. | Float | 0 |
| `projectile-vert-spread` | **Since Beta 14.** Effectively the opposite of vertical accuracy. A higher number means less accuracy. | Float | 0 |

# Example:

```yaml
Homing-Missile:
    spell-class: ".targeted.HomingMissileSpell"
    name: "Homing Missile"
    range: 100
    cast-item: bone
    permission-name: homing_missile
    projectile-velocity: 15
    projectile-inertia: 1.5
    max-duration: 5
    tick-interval: 1
    special-effect-interval: 1
    relative-offset: 1,1,0
    target-relative-offset: 0,1,0
    can-target: players,nonplayers
    spell: DMG_HOMING_MISSILE
    effects:
        eff1:
            position: special
            effect: effectlib
            effectlib:
                class: SphereEffect
                particle: REDSTONE
                color: FF00FF
                radius: 0.35
                particles: 20
                iterations: 1
                period: 1
                visibleRange: 100
DMG_HOMING_MISSILE:
    spell-class: ".targeted.PainSpell"
    helper-spell: true
    damage: 4
    ignore-armor: true
```
