[Beta 11 changelog]: https://gist.github.com/JasperLorelai/fe35110079452730589deb3d0498e86b

### Notes
This is a list of all user-relevant changes made after the Beta 10 release and leading up to Beta 11's release. I copied it from [the proposed changelog][Beta 11 changelog] to here to serve as a list of things that needs to be documented on the wiki. Once something is documented, it should be removed from this page. Once all changes are documented, the page should be removed.

### TODO:
At the moment of writing this page, the strike down marked items (~~like this~~) are items that were included in the Beta 11 changelog. I don't know if they were documented on the wiki or not, I just chose to mark them out like that. Remove them as any other element, as instructed above, if they were documented.

### Changes:

* ~~Updated to **1.18.2**.~~
* You can use the MiniMessage format in places like `str-` messages, magic items (names, lore, book pages), conjure book, etc. https://docs.adventure.kyori.net/minimessage/
* ~~Added **Loop** spell - an official replacement for the traditional "multi-loop" concept.~~
* ~~Added `loopactive (loopSpell)` and `ownedloopactive (loopSpell)` modifier conditions.~~
* Cleanse spell supports `loop:(loopSpell)` prefix in the `remove` property.
* ~~Added `spell-on-entity-location` to **Beam**, **Bow**, and **Projectile** spells.~~
* Added `targetedblock.x`, `targetedblock.y`, `targetedblock.z` (eye location) data elements to **Data** spell.
* ~~Added `force` property to particle spell effects.~~
* ~~Added `str-on-teach` for spells.~~
* For the **Glow** spell: removed `client-side`, added `visible-to-everyone"` and `visible-to-caster`.
* ~~Added `error-log-limit` to `general.yml` - defines max number of error files.~~
* ~~Added targeted **Riptide** spell, with `duration`.~~
* ~~Added `riptiding` modifier condition.~~
* Added `required` (bool) and `prompt` (string) to **ResourcePack** spell.
* Added `open-instead` (bool) to **ConjureBook** spell.
* ~~Added `world.time` and `world.gametime` data elements.~~
* ~~Added cancelable passive triggers:~~
  * ~~Each argument here can be a magic item or `any`:~~
    - ~~`anvil (first) (second) (result)`~~
    - ~~`grindstone (upper) (lower) (result)`~~
    - ~~`smith (first) (second) (result)`~~
  * ~~Supports a list of magic items.~~
    - ~~`enchant (magicItem1)|(magicItem2)|...`~~
    - ~~`prepareenchant (magicItem1)|(magicItem2)|...`~~
* Optimised entity targeting.
* Conversation spell and variable scoreboards now support colors.
* **Replace spell** now supports block data instead of just material names.
* Changes to **LightWalk** spell:
  * Removed `material`
  * Added `block-type` which supports block data (default: `light`)
  * Added `y-offset` (default: `0`)
  * Due to default block changes, `allowed-types` now only contains `air`.
* The **Velocity** spell, still "instant", now supports targetting - usually as a subspell.
* AreaEffectSpell no longer fails when casted as a subspell if `fail-if-no-targets` is set to false.
* Damage spells now update the "last damage" value of the entity. (fixed `meta_last_damage` when using `ignore-armor`).
* Fixed durability `cost`.
* Fixed modifier contitions: `angle`, `advancement`, `hasmark`, and `blocking`.
* Fixed the `/ms resetcd` command activating shared cooldowns.