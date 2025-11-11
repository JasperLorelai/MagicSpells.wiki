# Table of Contents

- [Introduction](#introduction)
- [Bukkit Damage Causes](#bukkit-damage-causes)
- [Deprecations by Spell](#deprecations-by-spell)
    - [`.buff.InvulnerabilitySpell`](#buffinvulnerabilityspell)
        - [`damage-causes`](#buffinvulnerabilityspell-damage-causes)
    - [`.buff.ResistSpell`](#buffresistspell)
        - [`normal-damage-types`](#buffresistspell-normal-damage-types)
    - [`.buff.MinionSpell`](#buffminionspell)
        - [`baby`](#buffminionspell-baby)
    - [`.targeted.DotSpell`](#targeteddotspell)
        - [`damage-type`](#targeteddotspell-damage-type)
    - [`.targeted.DrainlifeSpell`](#targeteddrainlifespell)
        - [`health` drain type](#targeteddrainlifespell-health-drain-type)
    - [`.targeted.PainSpell`](#targetedpainspell)
        - [`damage-type`](#targetedpainspell-damage-type)
    - [`.PassiveSpell`](#passivespell)
        - [Passive Triggers](#passive-triggers)
            - [`fataldamage`](#passivespell-passive-triggers-fatal-damage)
            - [`givedamage`](#passivespell-passive-triggers-give-damage)
            - [`takedamage`](#passivespell-passive-triggers-take-damage)
- [Modifiers](#modifiers)
    - [Modifier Conditions](#modifier-conditions)
        - [`hasitem`](#modifier-condition-hasitem)
- [Spell Effects](#spell-effects)
    - [`gametestaddmarker`](#spell-effect-gametestaddmarker)
    - [`gametestclearmarkers`](#spell-effect-gametestclearmarkers)


# Introduction

A feature is deprecated when its use is heavily discouraged. Deprecations are usually issued because the feature is poorly implemented, and are generally accompanied by a better alternative. Deprecated features may be removed in future releases, after adequate time is given to migrate away from their use.


# Bukkit Damage Causes

Many deprecated spell options reference Bukkit damage causes, as listed [here](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html). Bukkit damage causes are a legacy representation of Minecraft's base damage types. These damage causes do not properly align with Minecraft's damage type system; multiple damage types can be represented as a single damage cause, or have no corresponding damage cause. Additionally, they cannot represent data-driven damage types added by datapacks and plugins.

Some spell classes that deal damage, such as `.targeted.PainSpell`, have options to specify a Bukkit damage cause. These options do not work properly, as there is no mechanism to damage with the provided Bukkit damage cause. Instead, these spell classes fire a fake damage event with the provided damage cause prior to dealing damage. An event is used to notify plugins that an action is being performed - for example, an event is fired whenever an entity takes damage. Firing an event does not perform the action; in firing a fake damage event, these spell classes cause a variety of issues with plugins listening to these events, including MagicSpells. For example, `.targeted.PainSpell` can cause a `givedamage` passive trigger to fire multiple times - first with the damage cause specified by the `PainSpell`'s `damage-type` option, and again when the damage is actually dealt, which will always be with the `ENTITY_ATTACK` damage cause.

As such, all options relying on Bukkit damage causes are deprecated.


# Deprecations by Spell

## [`.buff.InvulnerabilitySpell`](InvulnerabilitySpell)

| Option | Reason | Replacement |
| :----: | :----- | :---------- |
| <a id="buffinvulnerabilityspell-damage-causes"></a>`damage-causes` | Relies on [Bukkit damage causes](#bukkit-damage-causes). | Use the `damage-types` option. |


## [`.buff.ResistSpell`](ResistSpell)

| Option | Reason | Replacement |
| :----: | :----- | :---------- |
| <a id="buffresistspell-normal-damage-types"></a>`normal-damage-types` | Relies on [Bukkit damage causes](#bukkit-damage-causes). | Use the `damage-types` option. |


## [`.buff.MinionSpell`](MinionSpell)

| Option | Reason | Replacement |
| :----: | :----: | :---------: |
| <a id="buffminionspell-baby"></a>`baby` | The `baby` option of `MinionSpell` overrides the one from `minion` **Entity Data** option. | If `minion` is used, don't use the spell's `baby` option, but the one in `minion`. |


## [`.targeted.DotSpell`](DotSpell)

| Option | Reason | Replacement |
| :----: | :----- | :---------- |
| <a id="targeteddotspell-damage-type"></a>`damage-type` | Relies on [Bukkit damage causes](#bukkit-damage-causes). | Use the [`.targeted.DamageSpell`](DamageSpell) and [`.targeted.LoopSpell`](LoopSpell) spell classes. |


## [`.targeted.DrainlifeSpell`](DrainlifeSpell)

| Option | Reason | Replacement |
| :----: | :----- | :---------- |
| <a id="targeteddrainlifespell-health-drain-type"></a>`health` [drain type](DrainlifeSpell#drain-types) | Relies on [Bukkit damage causes](#bukkit-damage-causes). | Use the `health_points` drain type.<sup>[\[1\]](#targeteddrainlifespell-note-1)</sup> |

1. <a id="targeteddrainlifespell-note-1"></a> Prior to 4.0 Beta 17, `health` had been the default drain type. As of 4.0 Beta 17, `health_points` has become the default; as the option does not respect the `damage-type` and `ignore-armor` options, the `drain-damage-type` option should be used to replace them.


## [`.targeted.PainSpell`](PainSpell)

| Option | Reason | Replacement |
| :----: | :----- | :---------- |
| <a id="targetedpainspell-damage-type"></a>`damage-type` | Relies on [Bukkit damage causes](#bukkit-damage-causes). | Use the [`.targeted.DamageSpell`](DamageSpell) spell class. |


## [`.PassiveSpell`](PassiveSpell)

### Passive Triggers

| Passive Trigger | Reason | Replacement |
| :----: | :----- | :---------- |
| <a id="passivespell-passive-triggers-fatal-damage"></a>[`fataldamage`](Passive-Listener-Fatal-Damage) | Relies on [Bukkit damage causes](#bukkit-damage-causes), and can be inaccurate.<sup>[\[1\]](#passivespell-passive-triggers-note-1)</sup> | Use the [`damage`](Passive-Listener-Damage)<sup>[\[2\]](#passivespell-passive-triggers-note-1)</sup> or [`death`](Passive-Listener-Death) passive triggers. |
| <a id="passivespell-passive-triggers-give-damage"></a>[`givedamage`](Passive-Listener-Give-Damage) | Relies on [Bukkit damage causes](#bukkit-damage-causes). | Use the [`damage`](Passive-Listener-Damage) passive trigger with `mode: give`. |
| <a id="passivespell-passive-triggers-take-damage"></a>[`takedamage`](Passive-Listener-Take-Damage) | Relies on [Bukkit damage causes](#bukkit-damage-causes). | Use the [`damage`](Passive-Listener-Damage) passive trigger with `mode: take`. |

1. <a id="passivespell-passive-triggers-note-1"></a> A variety of factors can cause the trigger not to fire, or to fire erroneously.
2. <a id="passivespell-passive-triggers-note-2"></a> The [`damage`](Passive-Listener-Damage) passive trigger has a `minimum-damage` option that can simulate the [`fataldamage`](Passive-Listener-Fatal-Damage) passive trigger with variable replacement; this can only currently be used for players.


# Modifiers

## Modifier Conditions

| Condition | Reason | Replacement |
|:---------:|:-------|:------------|
| <a id="modifier-condition-hasitem"></a>`hasitem` | Use of conditions like `hasitemprecise`, which use the Magic Item format, is preferred. Conditions that don't use it were planned for deprecation for a while. We recently found many issues with `hasitem` and decided to deprecate it early. | Use the `hasitemprecise` condition. |



# Spell Effects

| Effect | Reason | Replacement |
|:------:|:-------|:------------|
| <a id="spell-effect-gametestaddmarker"></a>`gametestaddmarker`<br/>&<br/><a id="spell-effect-gametestclearmarkers"></a>`gametestclearmarkers` | Capabilities to customise the debug marker have been removed by Minecraft. | No replacement. |



---
<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2><i>Magic without writing Java</i></h2>
    <h6><i>This is just some padding so that the header linking experience is better.</i></h6>
    <br>
    <img src="https://files.jasperlorelai.eu/magicspells/images/readme_icon.png" alt="MagicSpells Icon">
    <hr>
</div>
