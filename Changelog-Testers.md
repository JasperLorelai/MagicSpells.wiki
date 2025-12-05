> [!NOTE]
> `4.0 Beta 18` has been tested on `1.21.10`.

<!--
  Please don't use relative links to the wiki page, as this ensures the markdown is valid in Releases.

  Commits since last build: https://github.com/TheComputerGeek2/MagicSpells/compare/4.0-Beta-17...main
  Commits since last edit: https://github.com/TheComputerGeek2/MagicSpells/compare/5ec8294...main
-->


## Breaking Changes:

- The `item` option that was added to the `item` **Entity Data** in the previous test build was renamed to `dropped-item`.
- The `gametestaddmarker` and `gametestclearmarkers` have been deprecated and no longer work because Mojang removed access to customise the feature.



## Changes:

- The `isnpc` modifier condition now passes for all mannequin entities.
- `ConjureSpell`'s `auto-equip` now works with all items with the `equippable` item component.



## Additions:



## Fixes:

- Fixed an issue with `ResistSpell` sending a warning with `damage-types: true` - despite the feature working.
- Fixed an issue causing `FireballSpell`, `ForcetossSpell`, `GeyserSpell`, `ThrowBlockSpell`, and `LightningSpell` not to be detected by `DamageEmpowerSpell`.
