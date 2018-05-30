Since Nisovin left the plugin we've added heaps of modifiers, spells, and more to the plugin. This will list each addition in detail.

## Changes in `3.5-dev-18x`
### Spell Changes
* `.instant.BeamSpell` now supports various new options similar to particle projectiles.
   * `stop-on-hit-entity` causes the beam to not pass through entities. Defaults `false`.
   * `stop-on-hit-ground` causes the beam to stop when hitting the ground. Defaults `false`.
   * `beam-vert-offset` changes the vertical offset at which the beam originally fires. Defaults `0`.
   * `beam-horiz-offset` changes the horizontal offset at which the beam originally fires. Defaults `0`.
   * `rotation` adds a curve as the beam fires. Defaults `0`.
   * `vertical-hit-radius` expands the vertical hit radius of the beam. Defaults `2`.
   * `hit-radius` expands the hit radius of the beam. Defaults `2`
   * `relative-offset` augments the starting offset based on where the player is looking based on x,y,z. Defaults `0,0,0`
* `.targeted.GripSpell` now supports relative offset and `trail`/`line` effect positions.
   * `relative-offset` modifies the teleport location based on x,y,z. Defaults `0,0.5,0`.
* `.targeted.TeleportSpell` now supports 4 new values.
   * `relative-offset` changes the relative offset of the teleport. Defaults `0,0.1,0`
   * `pitch` defaults `0`
   * `yaw` defaults `0`
   * `str-cant-teleport` causes a message to appear when a teleport fails. 
* `.targeted.OrbitSpell` now supports 12 new values and supports the `special` and `target` effect positions.
   * `start-horiz-offset` changes the horizontal offset of the orbit (in degrees). Defaults `0`.
   * `spell-on-hit-ground` casts a spell whenever the orbit collides with a block.
   * `stop-on-hit-ground` causes the orbit to stop when hitting the ground. Defaults `false`.
   * `spell-on-hit-entity` casts a spell whenever the orbit collides with an entity other than the caster.
   * `stop-on-hit-entity` causes the orbit to stop when hitting an entity. Defaults `false`.
   * `hit-radius` sets the horizontal hitbox radius for spells to hit. Defaults `0`.
   * `vertical-hit-radius` sets the vertical hitbox radius for spells to hit. Defaults `0`.
   * `can-hit` sets what counts ad an entity to hit (list). Defaults `null`.
   * `horiz-expand-radius` expands the orbit radius horizontally over `horiz-expand-delay`.
   * `horiz-expand-delay` expands the orbit over a set amount of ticks.
   * `vert-expand-radius` expands the orbit radius vertically over `vert-expand-delay`.
   * `vert-expand-delay` expands the orbit over a set amount of ticks.
* `.targeted.HomingArrowSpell` now supports projectile types.
   * `projectile-type` defaults `arrow`.
* `.targeted.CleanseSpell` fixed an issue where the cleanse spell would only cleanse some buffs and not all.
* `.targeted.HomingMissileSpell` now supports 9 new values.
   * `hit-air-during` whether or not to hit entities along the way to its target. Defaults `false`
   * `spell-on-hit-air` spell to cast when hitting non targeted players while in air.
   * `spell-interval` how fast to check if the spell should hit.
   * `hit-ground` whether or not to hit the ground when chasing the target. Defaults `false`
   * `stop-on-hit-ground` whether or not to stop when the projectile hits the ground. Defaults `false`
   * `spell-on-hit-ground` spell to cast when hitting the ground.
   * `hit-air-after-duration` whether or not to fire a spell at the end of the duration. Defaults `false`
   * `spell-after-duration` spell to fire at the end of the missiles life.
   * `relative-offset` whether or not to modify the starting location based on relative x,y,z. Defaults `0,0.6,0`

### Modifier Changes
* `storm` was forked into three modifiers to support the two types of weather individually.
   * `thundering` will pass if there is currently a thunder storm.
   * `raining` will pass if it is only raining.
   * `storm` will pass with either of the above true.