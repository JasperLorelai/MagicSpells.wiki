> [!NOTE]
> `4.0 Beta 19` has been tested on `1.21.10` and `1.21.11`.

<!--
  Please don't use relative links to the wiki page, as this ensures the markdown is valid in Releases.

  Commits since last build: https://github.com/TheComputerGeek2/MagicSpells/compare/4.0-Beta-18...main
  Commits since last edit: https://github.com/TheComputerGeek2/MagicSpells/compare/2ab070d...main
-->



### Breaking Changes:

- Removed `/ms util download/update/saveskin` and their permissions (`magicspells.command.util.download/update/saveskin`).
- `/ms magicitem` syntax changed from `<magicItem> [amount] [player]` to `<players> <magicItem> [amount] --drop-leftover`.
- The `-p:<power>` flag has changed on `/ms cast` commands to `--power <power>` or `-p <power>`.



### Changes:

- All commands now support MC entity selectors.
- `/ms reload [players]` - now supports multiple entities.
- `/ms resetcd` - now supports multiple living entities and offline players instead of just an online player.
- `/ms mana reset/add/set/updaterank` - now supports multiple players.
- `/ms cast as/on` - now supports a living entity selector instead of just a player.
- `/ms cast at` - now supports the tilde (`~`) and caret (`^`) notation for coordinates, `--power` flag, as well as `[spellArgs]`.
- In `mana.yml` the options `default-prefix`, `default-color-full`, and `default-color-empty` (and rank's `prefix`, `color-full`, and `color-empty`) have been replaced in favour of `default-bar-format` (and rank's `bar-format`) as [Formatted Text](https://github.com/TheComputerGeek2/MagicSpells/wiki/Expression#formatted-text).
- Added `text-format` to `general.yml` as a replacement for `text-color`.
