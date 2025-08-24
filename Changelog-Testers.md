> [!NOTE]
> `4.0 Beta 18` has been tested on `1.21.4`-`1.21.8`.

<!--
  Please don't use relative links to the wiki page, as this ensures the markdown is valid in Releases.

  Commits since last build: https://github.com/TheComputerGeek2/MagicSpells/compare/4.0-Beta-17...main
  Commits since last edit: https://github.com/TheComputerGeek2/MagicSpells/compare/6476617...main
-->



## Changes:

- The `ExternalCommandSpell` option `command-to-execute-later` can now use the rest of the available placeholders.
- The default value for `ops-ignore-(reagents/cooldowns/cast-times)` in `general.yml` has been changed to `false`.
- Added `namespaced-key` to custom recipes as a more appropriate alias to `namespace-key`. Any namespace may now be used, while `magicspells` remains the default.
- Custom recipe choices now support item and block tags. Tags can now be prefixed with `#` instead of just `tag:`.
- Added [Predicate](https://github.com/TheComputerGeek2/MagicSpells/wiki/Other-Data-Types#predicate) support to `ResistSpell`, `InvulnerabilitySpell` and `damage` passive trigger's Damage Type list.
- With `can-cast-with-item: false`, spells will remain disabled from casting with items, but the spell will now be bound to its cast item.
- Most teleportations done by MagicSpells will now attempt to retain passengers if the teleportation origin and destination are done in the same world.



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



## Fixes:

- Fixed an issue with `MagnetSpell` where items could be picked up when they had data preventing normal pickup.
- Fixed an issue with the Magic Items caching being unlimited, causing lag when accessed in some cases.
- Fixed an issue with `meta_altitude` not considering the world's heightmap or, in some cases, non-passable blocks other than air.
- Fixed Magic Item `fake-glint` not applying the `enchantment_glint_override` item component added in `1.20.x`.
