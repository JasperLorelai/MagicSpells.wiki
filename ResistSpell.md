[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/ResistSpell.java)

```yml
spell-class: ".buff.ResistSpell"
```



# Targeting:

This spell can be cast by/on all living entities.



# Description:

A buff spell that reduces the amount of damage taken from specified sources.



# Buff Uses:

Buff spell [Uses](Buff-Spell#uses) increment whenever the entity resists a spell.



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `multiplier` | Defines how much to reduce the damage taken. Accepts decimal values; use a number below 1 to make it reduce damage. 0.5, for example, will reduce incoming damage by 50%. | Float | `0.5` | `true` |
| `power-affects-multiplier` |  | Boolean | `true` | `true` |
| `constant-multiplier` | **Since 4.0 Beta 13.** Defines expression evaluation behaviour. | Boolean | `true` | `true` |
| `flat-modifier` | **Since 4.0 Beta 14.** Applies a flat modifier to damage. | Double | `0` | `true` |
| `power-affects-flat-modifier` | **Since 4.0 Beta 14.** | Boolean | `true` | `true` |
| `constant-flat-modifier` | **Since 4.0 Beta 14.** Defines expression evaluation behaviour. | Boolean | `true` | `true` |
| `spell-damage-types` | A filter list of damage tags. **Since 4.0 Beta 16** you can list `*` to filter all damage types. | String List |  | `false` |
| ~~`normal-damage-types`~~ | A filter list of damage causes.<br/><br/>**Since 4.0 Beta 16** you can list `*` to filter all damage types.<br/><br/>**Since 4.0 Beta 17** this option [has been deprecated](Deprecations#buffresistspell-normal-damage-types) in favour of `damage-types`. | [DamageCause](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) List |  | `false` |
| `damage-types` | **Since 4.0 Beta 17.** `true` for all types, otherwise a list of [Damage Types](Registry#damage-type) or [Damage Type Tags](Registry#damage-type-tags) (prepend with `#`).<br><br>**Since 4.0 Beta 18,** this may be a string [Predicate](Other-Data-Types#predicate) of previously mentioned values. |  | `false` | `false` |



# Example:

```yml
Pavise:
    spell-class: ".buff.ResistSpell"
    duration: 6
    toggle: false
    str-cast-self: "**Pavise**"
    str-fade: "&7**Pavise Over**"
    damage-types: [player_attack, mob_attack]
    multiplier: 0.5
```
