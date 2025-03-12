> [!NOTE]
> `4.0 Beta 17` has been tested on `1.21.4`.

<!--
  Please don't use relative links to the wiki page, so the markdown is valid in Releases.

  Commits since last build: https://github.com/TheComputerGeek2/MagicSpells/compare/4f27f4b...main
  Commits since last edit: https://github.com/TheComputerGeek2/MagicSpells/compare/680f633...main
-->



## Changes:

- The `invert` and `pass-power` subspell cast arguments now support expressions.



## Additions:

- Added `health` (Double) option to Entity Data.
- Added `attribute-modifiers` ([Attributes](https://github.com/TheComputerGeek2/MagicSpells/wiki/Attributes)) option to Entity Data.
- Added the `pass-args` subspell cast argument. With `pass-args=true`, arguments from the parent spell cast are used for the subspell cast, instead of the value of the `args` subspell cast argument.



## Fixes:

- Fixed an issue with `AreaEffectSpell` not shuffling collected targets.
- Fixed an issue where boolean expressions used `false` for invalid values, instead of the supplied default value.
- Fixed an issue with `ResistSpell` not properly checking `damage-types`.
