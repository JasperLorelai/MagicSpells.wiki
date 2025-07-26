# Description:

An expression is a syntax that evaluates to a final value when executed. Some examples of this are:
- Messages with placeholders that are replaced with different values before being used. (e.g. `"%a casted a spell"`, `"Health: %var:meta_current_health:0%"`, etc.)
- [[Variable Modification]] being triggered, where the value is stored back in the same variable.
- [`SlimeSizeSpell`](SlimeSizeSpell), where the expression evaluated uses the slime's original size to apply the evaluated value to its size.



---
# Placeholders:

Here's a list of MS placeholders:
- For documentation, required parameters are in `<>`, optional are in `[]`.
- PAPI placeholders can be resolved by non-player entities - the expansion does its own logic for such cases.
- Variable placeholders do not work for non-player entities unless the variable is of a global type.
- You cannot put MS placeholders inside each other (e.g. `%var:%arg:1:0%:0%`). One must end before another is specified. You can however put PAPI's inner placeholders inside each other (e.g. `%a_{b_{c}}%`). [MS has a PAPI Expansion](https://github.com/JasperLorelai/Expansion-MagicSpells) with which you can do something like: `str-cast-self: %papi:ms_cooldown_now_{ms_selectedspell},0% seconds left`

| Format | Description |
|--------|-------------|
| `%var:<varName>:[precision]%` | Return the [recipient](#recipient)'s variable value. `precision` defines decimal places. |
| `%castervar:<varName>:[precision]%` | Same as above, but for the caster. |
| `%targetvar:<varName>:[precision]%` | Same as above, but for the target. |
| `%playervar:<player>:<varName>:[precision]%` | `player` can be the username of a player. |
| `%arg:<index>:<default>%` | Returns the spell's cast argument value. `index` starts at 1. Spell arguments are passed from subspell to subspell, created either with the cast command (e.g. `/c spellName arg1 arg2 ...`) or (**since 4.0 Beta 13**) with the [`args` sub-spell cast argument](Cast-arguments#args). |
| `%papi:<placeholder>%` | **Since 4.0 Beta 13.** For [PlaceholderAPI](https://wiki.placeholderapi.com/) placeholders ([list](https://wiki.placeholderapi.com/users/placeholder-list/)). Returns the placeholder's value parsed against the [recipient](#recipient). Supports inner PAPI placeholders with `{}` (e.g. `%papi:animations_<appear>{player_name}</appear>%`). |
| `%casterpapi:<placeholder>%` | **Since 4.0 Beta 13.** Same as above, but for the caster. |
| `%targetpapi:<placeholder>%` | **Since 4.0 Beta 13.** Same as above, but for the target. |
| `%playerpapi:<player>:<placeholder>%` | `player` can be a player's username. |



---
# String:

* String expressions support [placeholder](#placeholders) text replacement.
* Additional placeholders used in string expressions are:
  - List:
    * `%a` for the caster's [Entity Name](#entity-name).
    * `%t` for the target's [Entity Name](#entity-name).
    * `%r` for the [recipient](#recipient)'s [Entity Name](#entity-name).
  - **Since 4.0 Beta 18**:
    * `%a_uuid` for the caster's UUID.
    * `%t_uuid` for the target's UUID.
    * `%r_uuid` for the [recipient](#recipient)'s UUID.


## Entity Name:

* If the entity is a player, this will return their username.
* **Since 4.0 Beta 14** if it's a non-player, it will return the entity's custom name first.
* If they don't have a custom name, it will return their configured name from `entity-names` in `general.yml`.
* If they don't have a configured name, it will return their custom or vanilla entity names (e.g. Zombie).



---
# Recipient:

Usually, the caster is also the recipient. In Buff spells, the recipient is the true target of the spell. Some spell effects, like the Toast effect, have an option called `use-viewer-as-default` which defines if the recipient should be the effect's viewer.



---
# Formatted Text:

* Formatted Text is normal string text which adds the [MiniMessage](https://docs.advntr.dev/minimessage/format.html) format with which you can add colors to your text (hex too), hover text, click actions, and some other features.
* You can also color text with legacy color codes [Minecraft uses](https://minecraft.wiki/w/Formatting_codes#Usage), or Spigot's where the code starts with `&` instead of `§`. You can specify legacy hex colors (e.g. `#c0ffee`) by using `&x&c&0&f&f&e&e` or `&#c0ffee` (but in MiniMessage that would look like `<color:#c0ffee>Text</color:#c0ffee>`).



---
# Rich Text:

Rich Text extends [string expressions](#string) by adding [Formatted Text](#formatted-text) to them. An example of Rich Text is: `str-cast-self: "<aqua>Health<white>: <red>%var:meta_current_health:0%<black>/</black>%var:meta_max_health:0%</red>"`

![Rich Text](https://files.jasperlorelai.eu/magicspells/images/expression_rich_text_example.png "Rich Text")



---
# Function:

> [!WARNING]
> This is only possible **since 4.0 Beta 13**. It has to be an unchanging "constant" value in older versions.

Function expression evaluates into one numeric output. They support [placeholder](#placeholders) value replacement. Note: we use [exp4j](https://www.objecthunter.net/exp4j/) for this.
An additional `power` [placeholder](#placeholders) is possible to use in these expressions, which refers to spell power (e.g. `damage: "4 * power"`).


## Constants:

| Name | Constant |
|:----:|:--------:|
| PI | `pi` or `π` |
| E | `e` |
| Golden Ratio | `φ` |


## Operators:

| Name | Example | Precedence |
|:-----|:-------:|:----------:|
| Addition | `2 + 2` | `20` |
| Subtraction | `2 - 2` | `20` |
| Multiplication | `2 * 2` | `30` |
| Division | `2 / 2` | `30` |
| Power | `2 ^ 2` | `80` |
| Unary Minus & Plus (Sign Operators) | `+2 - (-2)` | `60` |
| Modulo (remainder of division) | `2 % 2` | `30` |


## Math Functions:

| Name | Function | Description |
|:-----|:--------:|:------------|
| Sine | `sin(x)` |  |
| Cosine | `cos(x)` |  |
| Tangent | `tan(x)` |  |
| Cotangent | `cot(x)` | `1 / tan(x)` |
| Natural logarithm (base e) | `log(x)` |  |
| Logarithm (base 2) | `log2(x)` |  |
| Logarithm (base 10) | `log10(x)` |  |
| Logarithm of `x + 1` | `log1p(x)` |  |
| Absolute value | `abs(x)` |  |
| Arc cosine | `acos(x)` |  |
| Arc sine | `asin(x)` |  |
| Arc tangent | `atan(x)` |  |
| Cubic root | `cbrt(x)` |  |
| Nearest lower integer | `floor(x)` |  |
| Hyperbolic sine | `sinh(x)` |  |
| Square root | `sqrt(x)` |  |
| Hyperbolic tangent | `tanh(x)` |  |
| Hyperbolic cosine | `cosh(x)` |  |
| Nearest upper integer | `ceil(x)` |  |
| Power (`x ^ y`) | `pow(x, y)` |  |
| `e^x` | `exp(x)` |  |
| `e^x - 1` | `expm1(x)` |  |
| Signum | `signum(x)` | Returns `-1`, `0`, or `1` as the value of `x` is negative, zero, or positive. |
| Cosecant | `csc(x)` | `1 / sin(x)` |
| Secant | `sec(x)` | `1 / cos(x)` |
| Hyperbolic cosecant | `csch(x)` | `1 / sinh(x)` |
| Hyperbolic secant | `sech(x)` | `1 / cosh(x)` |
| Hyperbolic cotangent | `coth(x)` | `cosh(x) / sinh(x)` |
| Arbitrary base logarithm | `logb(value, base)` | `log(value) / log(base)` |
| Radian conversion | `toradian(x)` |  |
| Degree conversion | `todegree(x)` |  |


## Extra Functions:

| Function | Description |
|:--------:|:------------|
| `rand(x, y)` | Generate a random number from x to y. |
| `prob(p, x, y)` | A random (p%) chance to return x, else return y. |
| `min(x, y)` | Return the minimum of x or y. |
| `max(x, y)` | Return the maximum of x or y. |
| `select(v, x, y, z)` | If `v < 0`, return x, if `v = 0` return y, if `v > 0` return z. |



---
# Testing:

If it isn't clear if an option has support for expressions instead of constant values, use a placeholder or a function with a predictable value that differs from its default value (e.g. `1+1` for functions, `"%arg:10:x%"` for strings - default value `x` is used since 10th arg wasn't supplied).



---
<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2><i>Magic without writing Java</i></h2>
    <h6><i>This is just some padding so that the header linking experience is better.</i></h6>
    <br>
    <img src="https://files.jasperlorelai.eu/magicspells/images/readme_icon.png" alt="MagicSpells Icon">
    <hr>
</div>

