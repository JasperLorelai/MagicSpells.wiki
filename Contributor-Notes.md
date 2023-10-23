> [!NOTE]
> **To Wiki Contributors:**
>
> Below is the complete changelog for Beta 13. If you want to document something from it or notice that it has been documented, please remove it from this page. Please leave a version notice for the documented item because as of writing we support Beta 11 through 13.

# Table Of Contents:

- [GVR](#gvr)
  * [Unsupported](unsupported)
  * [Placeholders](#placeholders)
  * [Functions](#cunctions)
    - [Operators](#operators)
    - [Built-in Functions](#built-in-functions)
    - [Extra Functions](#extra-functions)
  * [GVR Spell Options](#gvr-spell-options)
- [New Sub-spell Cast Arguments](#new-sub-spell-cast-arguments)
- [Entity Data Changes](#entity-data-changes)
  * [Mutual Options](#mutual-options)
  * [Block Display Options](#block-display-options)
  * [Item Display Options](#item-display-options)
  * [Text Display Options](#text-display-options)
- [Other Changes](#other-changes)



###### [Back to Top](#table-of-contents)
---
# GVR:

A long-awaited feature for MagicSpells is **Global Variable Replacement**. Most options now support the ability to hold a dynamic value by using our internal MS placeholders and external (PlaceholderAPI) placeholders for their values. They also support mathematical functions.


## Unsupported:

If you're unsure if an option has GVR support, use a placeholder or a (function if the option is numeric) with a predictable value (e.g. `damage: 1 + 1`). If the value resolves to what it should (e.g. 1 heart of damage), then it supports GVR. Otherwise, it will use the default value instead.

Modifiers for sure do not support GVR except for the variable modifier action - because [VariableMod](<https://github.com/TheComputerGeek2/MagicSpells/wiki/Variable-Modification#varmod>) supports them.
```yml
- always variable test_num;=%var:base_damage% + power^2
```

While options where you specify a spell name most likely do not support GVR, their cast arguments do. Here's an example of the `args` argument.
```yml
# Doesn't work
spell-on-hit: %var:spellName%
# Does work
spell-on-hit-entity: message(args=["%a sent you a kiss"])
```


## Placeholders:

Here's a list of MS placeholders:
- Required parameters are in `<>`, optional are in `[]`.
- PAPI placeholders can be resolved by non-player entities - the expansion does its own logic for such cases.
- Variable placeholders do not work for non-player entities unless the variable is of a global type.
- You cannot put MS placeholders inside each other. One must end before another is specified. You can however put PAPI's inner placeholders inside each other (e.g. `%a_{b_{c}}%`). [MS has a PAPI Expansion](<https://github.com/JasperLorelai/Expansion-MagicSpells>) with which you can do something like: `str-cast-self: %papi:ms_cooldown_now_{ms_selectedspell},0% seconds left`

| Format | Description |
|--------|-------------|
| `%var:<varName>:[precision]%` | Return the recipient's variable value. `precision` defines decimal places. |
| `%castervar:<varName>:[precision]%` | Same as above, but the recipient is always the caster. |
| `%targetvar:<varName>:[precision]%` | Same as above, but the recipient is always the target. |
| `%playervar:<player>:<varName>:[precision]%` | `player` can be a username of a player. |
| `%arg:<index>:<default>%` | Returns the spell's cast argument value. `index` starts at 1. Spell arguments are passed from subspell to subspell, created either with the cast command (e.g. `/c spellName arg1 arg2 ...`) or with the new `args` subspell argument (e.g. `spell: spellName(args=[1.5, "test"])`). |
| `%papi:<placeholder>%` | Return the placeholder's value parsed against the recipient. Supports inner PAPI placeholders with `{}` (e.g. `%papi:animations_<appear>{player_name}</appear>%`). |
| `%casterpapi:<placeholder>%` | Same as above, but the recipient is always the caster. |
| `%targetpapi:<placeholder>%` | Same as above, but the recipient is always the target. |
| `%playerpapi:<player>:<placeholder>%` | `player` can be a username of a player. |
| `%a` | Caster's name. This can only be used in string/text options. |
| `%t` | Target's name. This can only be used in string/text options. |
| `power` | Spell's power. This can only be used in numeric options. |



## Functions:

You can also use mathematical functions in numeric options (e.g. `damage: "%var:base_damage% + power^2"`). We use [exp4j](<https://www.objecthunter.net/exp4j/>) for this.


### Operators:

| Name | Example |
|------|---------|
| Addition | `2 + 2` |
| Subtraction | `2 - 2` |
| Multiplication | `2 * 2` |
| Division | `2 / 2` |
| Exponents | `2 ^ 2` |
| Unary Minus & Plus (Sign Operators) | `+2 - (-2)` |
| Modulo | `2 % 2` |


### Built-in Functions:

| Name | Function |
|------|----------|
| Absolute value | `abs` |
| Arc cosine | `acos` |
| Arc sine | `asin` |
| Arc tangent | `atan` |
| Cubic root | `cbrt` |
| Nearest upper integer | `ceil` |
| Cosine | `cos` |
| Hyperbolic cosine | `cosh` |
| Euler's number raised to the power (e^x) | `exp` |
| Nearest lower integer | `floor` |
| Logarithmus naturalis (base e) | `log` |
| Logarithm (base 10) | `log10` |
| Logarithm (base 2) | `log2` |
| Sine | `sin` |
| Hyperbolic sine | `sinh` |
| Square root | `sqrt` |
| Tangent | `tan` |
| Hyperbolic tangent | `tanh` |
| Signum function | `signum` |


### Extra Functions:

| Function | Description |
|----------|-------------|
| `rand(x,y)` | Generate a random number from x to y. |
| `prob(p,x,y)` | A random (p%) chance to return x, else return y. |
| `min(x,y)` | Return the minimum of x or y. |
| `max(x,y)` | Return the maximum of x or y. |
| `select(v,x,y,z)` | If `v < 0`, return x, if `v = 0` return y, if `v > 0` return z. |


## GVR Spell Options:

<details>

<summary>Here's a list of spell options added that configure GVR behaviour in spells.</summary>

| Class | Option and its default |
|-------|------------------------|
| `ItemSpray` spell effect | `resolve-force-per-item: false` |
| ClaritySpell | `constant-multiplier: true` |
| CombustSpell | `constant-fire-tick-damage: true` |
| ConfusionSpell | `power-affects-radius: true` |
| DamageEmpowerSpell | `constant-damage-multiplier: true` |
| DestroySpell | `resolve-damage-per-block: false`<br>`resolve-velocity-per-block: false`<br>`resolve-max-height-per-block: false`<br>`resolve-velocity-type-per-block: false` |
| DodgeSpell | `constant-distance: true` |
| DotSpell | `power-affects-damage: true` |
| DowseSpell | `power-affects-radius: true` |
| DrainlifeSpell | `power-affects-amount: true` |
| EmpowerSpell | `constant-multiplier: true` |
| EntombSpell | `power-affects-duration: true` |
| ExplodeSpell | `power-affects-explosion-size: true`<br>`power-affects-damage-multiplier: true` |
| FarmSpell | `power-affects-radius: true`<br>`resolve-growth-per-crop: false`<br>`resolve-crop-type-per-crop: false` |
| FireballSpell | `power-affects-damage-multiplier: true`<br>`power-affects-no-explosion-damage: true` |
| FlamewalkSpell | `constant-radius: true`<br>`constant-fire-ticks: true` |
| ForcebombSpell | `power-affects-force: true` |
| ForcepushSpell | `power-affects-force: true` |
| GeyserSpell | `power-affects-damage: true`<br>`power-affects-velocity: true` |
| GlowSpell | `power-affects-duration: true` |
| HealSpell | `power-affects-heal-amount: true` |
| HomingProjectileSpell | `power-affects-velocity: true` |
| LeapSpell | `power-affects-velocity: true` |
| LightningSpell | `power-affects-additional-damage: true` |
| MagnetSpell | `power-affects-radius: true`<br>`power-affects-velocity: true`<br>`resolve-velocity-per-item: false` |
| ManaRegenSpell | `constant-regen-mod-amt: true` |
| ManaSpell | `power-affects-mana: true` |
| ModifyCooldownSpell | `power-affects-seconds: true`<br>`power-affects-multiplier: true` |
| PainSpell | `power-affects-damage: true` |
| PhaseSpell | `power-affects-max-distance: true` |
| PurgeSpell | `power-affects-radius: true` |
| ReflectSpell | `constant-reflected-spell-power-multiplier: true` |
| RemoveMarksSpell | `power-affects-radius: true` |
| RepairSpell | `resolve-repair-amount-per-item: false` |
| ReplaceSpell | `resolve-duration-per-block: false` |
| ResistSpell | `constant-multiplier: true` |
| SeeHealthSpell | `constant-symbol: true`<br>`constant-bar-size: true` |
| SilenceSpell | `power-affects-duration: true` |
| SpellHasteSpell | `power-affects-cast-time-mod-amt: true`<br>`power-affects-cooldown-mod-amt: true`<br>`constant-cast-time-mod-amt: true`<br>`constant-cooldown-mod-amt: true` |
| StunSpell | `power-affects-duration: true` |
| ThrowBlockSpell | `power-affects-damage: true` |
| VelocitySpell | `power-affects-speed: true` |
| VolleySpell | `resolve-options-per-arrow: false` |
| WallSpell | `power-affects-wall-width: true`<br>`power-affects-wall-height: true`<br>`power-affects-wall-duration: true` |
| WindglideSpell | `constant-height: true`<br>`constant-velocity: true` |
| WindwalkSpell | `constant-max-y: true`<br>`constant-fly-speed: true`<br>`constant-max-altitude: true` |

</details>



---
# New Sub-spell Cast Arguments:

Read about what [Cast Arguments are here](<https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-arguments>). New arguments:
| Name | Example | Description |
|------|---------|-------------|
| `args` | `args=[1, 2.5, "text"]` | Arguments can then be fetched with the `%arg` [placeholder](#GVR). |
| `targeting` | `targeting=normal` | The option changes how a subspell is casted in regards to targeting an entity and/or location. The possible values are: `normal`, `entity_from_location`, `entity`, `location`, and `none` (without target). `normal` is the default value where targeting is determined automatically, with priority: `entity_from_location` -> `entity` -> `location` -> `none`, depending on whether the targeting option applies to the spell used in the subspell. |
| `pass-power` | `pass-power=true` | Defaults to true. |
| `pass-targeting` | `pass-targeting=true` | Default depends on spell which casted the sub-spell. |
| `invert` | `invert=false` | Defaults to false. When enabled, the following takes place:<br>- If a caster is present, it becomes an entity target.<br>- If an entity target is present, it becomes the caster.<br>- If both a caster and an entity target exist, `invert: true` swaps them. |



###### [Back to Top](#table-of-contents)
---
# Entity Data Changes:

- Added `glowing` (bool).
* Added `color` to Shulker in entity data ([list](<https://jd.papermc.io/paper/1.20/org/bukkit/DyeColor.html>)).
- Added entity types: `block_display`, `item_display`, and `text_display`. This refers to the new [Display entities added in 1.19.4](<https://minecraft.wiki/w/Display>).

**Below are new options related to Display entities.**


## Mutual Options:

| Option | Description |
|--------|-------------|
| `transformation` | Config section with options from the [Transformation config](#transformation-config) below. |
| `interpolation-duration` | Integer |
| `interpolation-delay` | Integer |
| `view-range` | Float |
| `shadow-radius` & `shadow-strength` | Float |
| `height` & `width` | Float |
| `billboard` | Can be [one of these](<https://jd.papermc.io/paper/1.20/org/bukkit/entity/Display.Billboard.html>). |
| `glow-color-override` | Color |
| `brightness` | Config section with Integer options `block` & `sky`. |


#### Transformation config:

| Option | Description |
|--------|-------------|
| `left-rotation` | Config section with options from the [Rotation Matrix config](#rotation-matrix-config) below. |
| `right-rotation` | Config section with options from the [Rotation Matrix config](#rotation-matrix-config) below. |
| `translation` | Either a string `"x,y,z"` or a config section with those keys. |
| `scale` | Either a string `"x,y,z"` or a config section with those keys. |


#### Rotation Matrix config:

Either in:

* Angle-axis form:
*
| Option | Description |
|--------|-------------|
| `angle` | Float |
| `axis` | Either a string `"x,y,z"` or a config section with those keys. |

* **Quaternion form**, which accepts either a string `"x,y,z,w"`, a config section with those keys, or a list with 4 items.
```yml
# Config
...-rotation:
  x: #x
  y: #y
  z: #z
  w: #w
# List
...-rotation:
  - #x
  - #y
  - #z
  - #w
```


## Block Display Options:

Accepts a key `block` with a Block Data string value.


## Item Display Options:

| Option | Description |
|--------|-------------|
| `item` | Magic Item |
| `item-display-transform` |  Can be [one of these](https://jd.papermc.io/paper/1.20/org/bukkit/entity/ItemDisplay.ItemDisplayTransform.html). |


## Text Display Options:

| Option | Description |
|--------|-------------|
| `line-width` | Integer |
| `background` | Hex color, but with support for Alpha `#AARRGGBB`. |
| `text-opacity` | Integer |
| `shadow` | Boolean |
| `see-through` | Boolean |
| `default-background` | Boolean |
| `alignment` | Can be [one of these](https://jd.papermc.io/paper/1.20/org/bukkit/entity/TextDisplay.TextAlignment.html). |



###### [Back to Top](#table-of-contents)
---
# Other Changes:

- You can now concatenate and repeat strings in string variable mods using the addition and multiplication operators, respectively.
```yml
variables:
    test_str:
        type: playerstring
        permanent: false
    test_str_2:
        type: playerstring
        permanent: false

test-repeat:
    spell-class: ".instant.DummySpell"
    variable-mods-cast:
        - test_str =abc
        - test_str *3
    # abcabcabc
    str-cast-self: "%var:test_str%"

test-concatenation:
    spell-class: ".instant.DummySpell"
    variable-mods-cast:
        - test_str =abc
        - test_str +def
        - test_str_2 =ghi
        - test_str +%var:test_str_2%
    # abcdefghi
    str-cast-self: "%var:test_str%"
```
- In `variable-mods-target` the player whose variable is modified is the target's by default. You can now change this by using: `caster:varName =<varMod>`
- DisguiseSpell now supports an alternative format for the disguise option. `disguise` can now be a string, using the same format as Lib's Disguises' disguise command, as shown [here](<https://www.spigotmc.org/wiki/lib-s-disguises-using-the-commands/#constructing-a-disguise-using-a-command>). **The old format for disguises is marked for removal.**
- DataSpell supports non-player entities if the variable the data will be stored to is of a global type.
- `variablestringequals` condition now supports comparing a variable to a variable, instead of only a variable to a static value.
- `potioneffect` condition now supports `<`, `>` and `=` as comparision operators.
- Added the `overground` condition. Takes an integer as an argument; checks whether the entity is over a solid block within the specified depth.
- `lightlevel` modifier condition's new format: `lightlevel <type>;>7` - type is optional and be: `any`, `block`, `sky`. It can be omitted (just `>7`), in which case it checks any like it used to.
- Added `los` (line of sight) modifier condition.
- Added `velocityactive (velocitySpell)` modifier condition.
- The `givedamage` and `takedamage` triggers no longer fire if the final damage of the event is 0.
- `fataldamage` trigger now has an optional **TriggerVar**: `fataldamage damageCause,damageCause,...`
- Added light to the `list` of pathable blocks for spells.
- Added BlockData variable replacement for `NovaSpell` and `NovaEffect`.
- `ReachSpell`, `BuildSpell`, `MaterializeSpell`, and `ZapSpell` now use block data instead of material for playing break effects.
- Added support for prepending `#` instead of `tag:` to specify tags in string-based spell filters.
- Added `defaults.yml` file which overrides the hardcoded spell default option values. The spell should be defined as a configuration section, the spell class is the identifier, then you define your own default spell values for the class.
```yml
".instant.LeapSpell":
    rotation: 0
    upward-velocity: 15
    forward-velocity: 40
    client-only: false
    cancel-damage: true
    add-velocity-instead: false
    power-affects-velocity: true
```
- All custom recipe ingredient options are no longer limited to material names; they may now be [material tags](<https://jd.papermc.io/paper/1.20/com/destroystokyo/paper/MaterialTags.html>) (singular or a yaml list of them) or magic items in a string/config format (also either singular or a yaml list of values).



###### [Back to Top](#table-of-contents)
