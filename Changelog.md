> [!NOTE]
> `4.0 Beta 18` has been tested on `1.21.10` and `1.21.11`.



## Breaking Changes:

- The `gametestaddmarker` and `gametestclearmarkers` have been deprecated and no longer work because Mojang removed access to customise the feature.



## Changes:

- The `ExternalCommandSpell` option `command-to-execute-later` can now use the rest of the available placeholders.
- The default value for `ops-ignore-(reagents/cooldowns/cast-times)` in `general.yml` has been changed to `false`.
- Added `namespaced-key` to custom recipes as a more appropriate alias to `namespace-key`. Any namespace may now be used, while `magicspells` remains the default.
- Custom recipe choices now support item and block tags. Tags can now be prefixed with `#` instead of just `tag:`.
- Added [Predicate](https://github.com/TheComputerGeek2/MagicSpells/wiki/Other-Data-Types#predicate) support to `ResistSpell`, `InvulnerabilitySpell` and `damage` passive trigger's Damage Type list.
- With `can-cast-with-item: false`, spells will remain disabled from casting with items, but the spell will now be bound to its cast item.
- Most teleportations done by MagicSpells will now attempt to retain passengers if the teleportation origin and destination are done in the same world.
- Spells and spell effect options no longer override the Entity Data configuration with their defaults (e.g. in `SpawnEntitySpell`, the `gravity` of Entity Data is overridden by the spell's `gravity`, whether set or left as default).
- The `armorstand` spell effect options `gravity` and `custom-name-visibility` now support expressions.
- The `isnpc` modifier condition now passes for all mannequin entities.
- `ConjureSpell`'s `auto-equip` now works with all items with the `equippable` item component.



## Additions:

- Added `%a_uuid`, `%t_uuid`, and `%r_uuid` placeholders.
- Added new spell effects:
  - [`completeusingitem`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Complete-Using-Item-Effect)
  - [`startusingitem`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Start-Using-Item-Effect)
  - [`stopusingitem`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Stop-Using-Item-Effect)
- Added `auto-discover` (boolean) to custom recipes. Crafting recipes marked as `true` (default) will be discovered by any online player, like before.
- Added [`potion`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Custom-Recipes#potion) custom recipe for brewing stands.
- Added [`hasrecipe`](https://github.com/TheComputerGeek2/MagicSpells/wiki/Condition-Has-Recipe) modifier condition.
- Added [`.targeted.DiscoverRecipeSpell`](https://github.com/TheComputerGeek2/MagicSpells/wiki/DiscoverRecipeSpell) for discovering or un-discovering recipes.
- Function expressions are now evaluated with **EvalEx** rather than **exp4j**. This adds multiple new functions to expressions, as well as boolean logic. Check out [the full list here](https://github.com/TheComputerGeek2/MagicSpells/pull/1008).
- Added `check-can-cast-with-item` to `BindSpell`, which defaults to `true`. When `false`, the `can-cast-with-item` will no longer prevent binding.
- Added `fake-blocks` boolean option (`true` by default) to `.targeted.NovaSpell` and `nova` spell effect.
- The `inventoryclick` Passive trigger now has a section format with the following options:
  - `click` - [ClickType](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/inventory/ClickType.html)
  - `action` - [InventoryAction](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/inventory/InventoryAction.html)
  - `slot-type` - [SlotType](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/inventory/InventoryType.SlotType.html)
  - `hotbar-item` - [Magic Item String](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Item-String) - Available with `click: number_key`
  - `current-item` - [Magic Item String](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Item-String)
  - `cursor-item` - [Magic Item String](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Item-String)
- Added `minion` option to `MinionSpell` which accepts an [Entity Data](https://github.com/TheComputerGeek2/MagicSpells/wiki/Entity-Data) configuration section. Due to conflicts, if `minion` is used, `baby` has to be configured within it, not the spell option.
- New Entity Data options:
  - [Nameable](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/org/bukkit/class-use/Nameable.html):
    - `custom-name` - [Rich Text](https://github.com/TheComputerGeek2/MagicSpells/wiki/Expression#rich-text)
  - [Entity](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/org/bukkit/entity/class-use/Entity.html):
    - `custom-name-visible` - Boolean
  - `item`:
    - `dropped-item` - [Vanilla item format](https://minecraft.wiki/w/Argument_types#item_stack) or [Magic Item String](https://github.com/TheComputerGeek2/MagicSpells/wiki/Magic-Item-String)- Added `shriek-delay` int option (defaulting to `0`) to `ParticleCloudSpell`. Used for configuring the `shriek` particle.
- Added `sculk-charge-rotation` float option (defaulting to `0`) to `ParticleCloudSpell`. Used for configuring the `sculk_charge` particle.
- Added `dragon-breath-power` float option (defaulting to `1`) to `particles` spell effect and `ParticleCloudSpell`. Used for configuring the `dragon_breath` particle.
- Added a `spell` section with `color` [Color](https://github.com/TheComputerGeek2/MagicSpells/wiki/Other-Data-Types#color) and `power` float options to `particles` spell effect and `ParticleCloudSpell`. Used for configuring the `effect` and `instant_effect` particles.
- Added `color` [Color](https://github.com/TheComputerGeek2/MagicSpells/wiki/Other-Data-Types#color) option to `particles` spell effect and `ParticleCloudSpell`. `argb-color` will now use `color` as a default value, so you can use it now when you don't need to modify the alpha channel of the color (opacity). It is mainly used for coloring the `flash` and `tinted_leaves` particles (which don't support opacity).
- EffectLib changes:
  - Added `dragonBreathPower` float option for `dragon_breath` particle.
  - Added `spellPower` float option, which can be used alongside `color` to color `effect` and `instant_effect` particles.
  - Added `trailDuration` integer option, which can be used alongside `color` and a target for the `trail` particle.



## Fixes:

- Fixed an issue with `MagnetSpell` where items could be picked up when they had data preventing normal pickup.
- Fixed an issue with the Magic Items caching being unlimited, causing lag when accessed in some cases.
- Fixed an issue with `meta_altitude` not considering the world's heightmap or, in some cases, non-passable blocks other than air.
- Fixed Magic Item `fake-glint` not applying the `enchantment_glint_override` item component added in `1.20.x`.
- Fixed an issue with `ResistSpell` sending a warning with `damage-types: true` - despite the feature working.
- Fixed a rounding issue with `MultiSpell` when using `enable-custom-spell-cast-chance`.
- Fixed an issue with `MinionSpell` option `mob-chances` not properly accounting for the weighted probability total being `> 100`.
- Fixed an issue with the `path_to` mob goal default speed being too slow.
- Fixed an issue causing `FireballSpell`, `ForcetossSpell`, `GeyserSpell`, `ThrowBlockSpell`, and `LightningSpell` not to be detected by `DamageEmpowerSpell`.
- EffectLib fixes:
  - Fixed `color` not coloring `flash` and `tinted_leaves` particles.
  - Fixed `entity_effect` particle behaving like a directional particle and ignoring `particleCount`.
  - Fixed `material` support for `block_crumble` and `block_marker` particle.
