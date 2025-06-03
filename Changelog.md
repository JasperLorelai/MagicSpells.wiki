> [!NOTE]
> `4.0 Beta 17` has been tested on `1.21.4` and `1.21.5`.

<!--
  https://github.com/TheComputerGeek2/MagicSpells/wiki/Changelog-Testers
-->


## Notes for developers:

As of [#1024](https://github.com/TheComputerGeek2/MagicSpells/pull/1024) `BuffSpell#turnOff` is no longer an abstract method, but it now calls `BuffSpell#turnOff(LivingEntity)` for all entities in a new `BuffSpell#getActiveEntities` method, so you don't have to call it yourself. When implementing Buff spells, please override `BuffSpell#getActiveEntities`, and if you implement `BuffSpell#turnOff` optionally, call `super.turnOff()`.



## Breaking Changes:

- The default value for the [`DrainlifeSpell`](https://github.com/TheComputerGeek2/MagicSpells/wiki/DrainlifeSpell) options `take-type` & `give-type` has been changed from [the deprecated `health` type](https://github.com/TheComputerGeek2/MagicSpells/wiki/Deprecations#targeteddrainlifespell-health-drain-type) to `health_points`. `health` and its related spell options `damage-type` and `ignore-armor`, which depend on [Bukkit Damage Causes](https://github.com/TheComputerGeek2/MagicSpells/wiki/Deprecations#bukkit-damage-causes), should be replaced with the new `drain-damage-type` option.
- Passive spells configured with `helper-spell: true` will now trigger for any player.
- The `ParticleCloudSpell` option `potion-effects` now relies on the common [Potion Effects List](https://github.com/TheComputerGeek2/MagicSpells/wiki/Potion-Effect-List) format, which causes a minor breaking change in the string variant of the format (`<potion> <duration> <amplifier> <ambient> <particles> <icon>`), where `ambient` now refers toggles `hidden`, and `particles` now toggles `ambient`.



## Changes:

- Removed character limitation (alphanumeric + `_`) on default values of the `%arg` placeholder in spell messages and string expressions.
- Removed `[3, 16]` length limitation on player names in string expressions for the `%playervar` and `%playerpapi` placeholders.
- Spell `cooldown` now supports [function expressions](https://github.com/TheComputerGeek2/MagicSpells/wiki/Expression#function).
- `RegrowSpell` can now target `bogged`.
- `ShearSpell` can now target all [`Shearable`](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/io/papermc/paper/entity/class-use/Shearable.html). Added `vanilla-sheep-shearing` boolean option for backwards compatibility, which defaults to `false`.
- Some of our features have been deprecated, and better alternatives have been added. More information can be found on the linked pages:
    - [`InvulernabilitySpell` - `damage-causes`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Deprecations#buffinvulnerabilityspell-damage-causes)
    - [`ResistSpell` - `normal-damage-types`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Deprecations#buffresistspell-normal-damage-types)
    - [`DotSpell` - `damage-type`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Deprecations#targeteddotspell-damage-type)
    - [`DrainlifeSpell` - `health`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Deprecations#targeteddrainlifespell-health-drain-type) drain type
    - [`PainSpell` - `damage-type`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Deprecations#targetedpainspell-damage-type)
    - [`fataldamage`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Deprecations#passivespell-passive-triggers-fatal-damage) passive trigger
    - [`givedamage`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Deprecations#passivespell-passive-triggers-give-damage) passive trigger
    - [`takedamage`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Deprecations#passivespell-passive-triggers-take-damage) passive trigger
    - [`hasitem`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Deprecations#modifier-condition-hasitem) modifier condition
- `MagicSpellsEntityDamageByEntityEvent` now has its own `HandlerList`; this requires plugins to listen for it explicitly. This event should generally not be used. `InvulnerabilitySpell`, `ResistSpell`, `fataldamage`, `givedamage`, `takedamage` still listen to the event for legacy support.
- Removed most usages of `MagicSpellsEntityDamageByEntityEvent`.
- Lowered the default value of the `buff-check-interval` option in `general.yml` from `100` to `1`.
- The `duration` option of buff spells now supports variable replacement.
- Non-players can now activate the `equip` and `unequip` passive triggers.
- The `invert` and `pass-power` subspell cast arguments now support expressions.
- Item **Entity Data** options, such as entity equipment and the `item_display`'s `item`, now support [string expressions](https://github.com/TheComputerGeek2/MagicSpells/wiki/Expression#string) and the [vanilla item format](https://minecraft.wiki/w/Argument_types#item_stack).
- Due to a [Paper bug](https://github.com/PaperMC/Paper/issues/10640) which causes maximum bow force not to be restrained in the `[0, 1]` interval, the default for the `BowSpell` option `maximum-force` has been changed from `1` to `0` so that it's not checked by default.
- Spell `effects` may now be a list of configuration sections rather than being mapped to a name.
  ```yml
  effects:
    - position: target
      effect: lightning
  ```



## Additions:

- Added [predefined spell tags](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter#description):
  - `magicspells:beneficial` for spells configured with `beneficial: true`
  - `magicspells:helper-spell` for spells configured with `helper-spell: true`
- The **Legacy String Spell Filter** now supports a new form of a [String Spell Filter](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Filter#string) with logical expressions. Some options that only supported the Config Spell Filter now also support the new String filter (but not the legacy one):
  - General Spell Config | `interrupt-filter`
  - `ImpactRecordSpell` | `filter`
  - `ListSpell` | `filter`
- Added meta variables:
  - `meta_attack_cooldown` - It gets the current cooldown for a player's attack, with `1.0` representing a fully charged attack.
  - `meta_current_tick`
  - `meta_body_yaw`
- Added the `respect-item-cooldowns` option to `general.yml`, which defaults to `false`. When `true`, an item with a cooldown (white hotbar overlay) cannot be used to cast or cycle spells.
- Spell `shared-cooldown` has been expanded with a [Config format and Spell Filters](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Configuration#shared-cooldown-entry).
- Added `usingitem` modifier condition. Passes if the Magic Item in the **ConditionArg** is actively "used" or consumed.
- Added the `transform-entities` option to `LightningSpell`. Defaults to `true`. When `transform-entities: false`, the lightning spawned by the spell will not transform entities (turn villagers into witches, pigs into zombified piglins, etc.).
- Added support for the `armorstand` effect on the `ProjectileSpell`.
- Added the [`input`](Passive-Listener-Input) passive trigger.
- Added the `input` modifier condition.
- Added the [`trail` section](Particles-Effect#trail) to the `particles` spell effect, for use with `particle-name: trail`.
- Added the `stop-on-success` option to `TargetedMultiSpell`. Defaults to `false`. Stops subspell processing when a subspell successfully casts.
- Added the `real-time-duration` option to buff spells. Defaults to `false`. When `true`, duration is tracked using real time, instead of ticks. As such, lag will not impact the duration of the buff spell.
- Added options to **Entity Data**:
  - `health` (Double)
  - [`attribute-modifiers`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Attributes)
  - [`potion-effects`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Potion-Effect-List)
- Added the `pass-args` subspell cast argument. With `pass-args=true`, arguments from the parent spell cast are used for the subspell cast, instead of the value of the `args` subspell cast argument.
- Added the [`.targeted.GlowSpell`](https://github.com/TheComputerGeek2/MagicSpells/wiki/GlowSpell) as a replacement to the now deprecated [`.targeted.ext.GlowSpell`](https://github.com/TheComputerGeek2/MagicSpells/wiki/DeprecatedGlowSpell).
- Added options `ParticleCloudSpell` to configure particles:
  - `dust_color_transition` - `color`, `to-color` and `size` options under a `dust-transition` section
  - `entity_effect` - `argb-color` option
- Added `apply-physics` to `ReplaceSpell`, a boolean option, defaulting to `true`.
- Added `wait-time` (Integer, defaults to `0`) to `particlecloud` spell effect. This overrides the default behaviour where the radius is ignored for 20 ticks and particles only spawn at the center of the cloud.
- Added `str-cant-cast-by-command` to `general.yml`. This lets you configure the existing message sent by `/ms cast self` (`/c`) when the spell is configured with `can-cast-by-command: false`.
- Spells with `helper-spell: true` now allow for any player to use their configured `incantations`.
- Added biome tag support to the `biome˙ modifier condition.
- Added the [`swinghand`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Swing-Hand-Effect) spell effect.


## Fixes:

- Fixed an issue where the `ModifyCooldownSpell` only worked if the spell was on cooldown.
- Fixed an issue with the `LightwalkSpell` throwing errors while turning off and not removing light blocks in some cases.
- Fixed an issue with the `LilywalkSpell` not working correctly.
- Fixed an issue with Subspell's `chance` cast argument being in the range `0-1` instead of `0-100`.
- Fixed an issue with the `ExternalCommandSpell`'s `block-chat-output` and `store-chat-output` options, which didn't correctly capture plugin chat message types. Those options unfortunately can no longer capture Vanilla command chat output.
- Fixed an issue with the `DisguiseSpell` sending errors when LibsDisguises wasn't present.
- Fixed an issue with the `SpawnEntitySpell` throwing an error during reload if an entity with `duration` did not expire.
- Fixed an issue with the `ticks` passive trigger causing errors when misconfigured.
- Fixed an issue with the `effectlib` effect particle `color` option throwing errors when set to `random`.
- Fixed an issue where playing the `entity` and `armorstand` effect with `delay` did not pass the spawned entities to spells that should remove them on reload or drag them along their path, such as orbits, projectiles, etc.
- Fixed an issue where the `HomingMissileSpell` was not cleaned up on plugin reload.
- Fixed an issue with the `vibration-origin` option that prevented it from functioning.
- Fixed an issue with the `stop-on-fail` option of `TargetedMultiSpell` that prevented delayed spells from being cancelled when a subspell cast failed.
- Fixed an issue with tick-based buff spell duration being inaccurate.
- Fixed an issue with `defaults.yml` that caused certain options to fail to inherit default values.
- Fixed an issue with string expressions and rounding in [placeholders](https://github.com/TheComputerGeek2/MagicSpells/wiki/Expression#placeholders) that supports specifying precision.
- Fixed an issue where orbit and buff spell effects stopped playing after player death even if the buff remained active. It will now resume after respawn.
- Fixed issues with `LoopSpell`:
  - If the target was a dead Player, the loop used to end instead of pausing.
  - If there was no target, the Loop didn't check if the caster was dead to cancel the loop or pause it if the caster was a Player.
  - If the Loop was cast without a caster, some errors used to be thrown under some circumstances.
- `UnbindSpell` no longer reloads the spellbook (which removes all active buffs of the target) when cast to unbind all spells of an item (`/c (unbind) *`).
- Fixed an issue with `AreaEffectSpell` not shuffling collected targets.
- Fixed an issue where boolean expressions used `false` for invalid values, instead of the supplied default value.
- Fixed an issue with the `ParticleCloudSpell` spawning in a cloud with a visible empty name tag even if `custom-name` was left empty.
- Fixed an issue with the `particlecloud` spell effect not playing correctly when played on an entity rather than a location.
- Fixed an issue with the color of the `entity_effect` particle in the `ParticleCloudSpell` being overridden by the `potion-effects` color.
- Fixed an issue with MagicSpells registering permissions, where they are now bulk-registered instead of individually, causing multiple recalculations. It also only added permissions on initial load, meaning that permission defaults would remain the same (e.g. `ops-have/ignore-...` options in `general.yml`). You should notice a significant reduction in the time taken for new spells to be loaded, whether on startup or later.
- Fixed an issue with `ProjectileSpell` that prevented effects in the `caster` and `target` effect positions from playing properly.
- Fixed an issue with the `hitarrow` and `missarrow` passive triggers that caused them to check the currently held item, instead of the item the arrow was shot with.
- Fixed an issue with `intermediate-special-effect-locations` option in `HomingMissileSpell` & `HomingProjectileSpell` always setting the value to `0`.
- Fixed an issue where the team applied to the non-players could not be identified through `onsameteam` & `onteam` modifier conditions.
- Fixed an issue where most buff spells during plugin reload did not run turn off logic properly, such as sending `str-fade` and casting `spell-on-end`.
- Since `1.21.2`, attributes were renamed to remove prefixes such as `generic`, `player`, and `zombie`. Since `4.0 Beta 16`, attribute meta variables have been automatically renamed. In this release, we have reintroduced the old meta variables for legacy support.
- Fixed an old issue where `MenuSpell` and `PlayerMenuSpell` spells with options that open new menu spells automatically close all menus with `stay-open: false` instead of only the initial menu.
