# Command Permissions:

Command permissions are documented on the [[Commands]] page.



# Mana Ranks:

Mana ranks can be assigned using the permission `magicspells.rank.(rank)`.



# OP Permissions:

> [!NOTE]
> **Avoid using wildcard permissions** `*` or `magicspells.*` because it can set some unwanted permissions, like `magicspells.notarget`. Only use the wildcards we document.

| Permission | Default | Description |
|:----------:|:-------:|:------------|
| `magicspells.noreagents` | OPs, depending on `ops-ignore-reagents` in `general.yml`, which defaults to `true`. | Allows the player to cast without needing reagents (`cost`). |
| `magicspells.nocooldown` | OPs, depending on `ops-cooldowns` in `general.yml`, which defaults to `true`. | Allows casting without being affected by cooldowns. |
| `magicspells.nocasttime` | OPs, depending on `ops-cast-times` in `general.yml`, which defaults to `true`. | Allows casting without being affected by cast times. |
| `magicspells.notarget` | `false` | Prevents being targeted by any targeted spells. |
| `magicspells.silent` | `false` | Prevents cast messages from being broadcast to players (e.g. `str-cast-self`, `str-cast-others`, etc.) |



# Advanced Permissions:

| Permission | Default | Description |
|:----------:|:-------:|:------------|
| `magicspells.advanced.list` | `false` | Documented in [`ListSpell`](ListSpell#description). |
| `magicspells.advanced.forget` | `false` | Documented in [`ForgetSpell`](ForgetSpell#description). |
| `magicspells.advanced.scroll` | `false` | Unused |
| `magicspells.advanced.*` | OPs, depending on `default-all-perms-false` in `general.yml` being `false`, which it is by default. | All three permissions **from above** will added by this parent permission. |
| `magicspells.advanced.spellbook` | `false` | Documented in [`SpellbookSpell`](SpellbookSpell#description). |
| `magicspells.advanced.imbue` | `false` | Documented in [`ImbueSpell`](ImbueSpell#description). |
| `magicspells.advanced.` + (`EnderchestSpell` name) | `false` | Documented in [`EnderchestSpell`](EnderchestSpell#description). |
| `magicspells.advanced.` + (`RecallSpell` name) | `false` | Documented in [`RecallSpell`](RecallSpell#description). |



# Spell Permissions:

When it comes to default spells, normal users do not know any spells when they first log in, other than `help` and `list`, because they are configured with `always-granted: true`. OPs have all spells because `general.yml` generates with `ops-have-all-spells` set to `true`.

OPs may teach spells to other players using the `/c teach` command spell. They can also grant the spells using grant permissions (`tempgrant` or `grant`). Spells can also be configured to be auto-granted using `always-granted: true` or through [Helper Spells](Spell-chaining#helper-spells).

| Permission | Default | Description |
|:----------:|:-------:|:------------|
| <a id=grant></a> |  |  |
| `magicspells.grant.`+[`(permission-name)`](#spell-permission-name) | `false` | This permission automatically grants the spells to a player without them needing to learn it, even if they don't have the `lean` permission for it. However, it will only be granted once their spellbook is reloaded using the [`/ms reload [player]`](Commands#ms-reload) command or by re-logging. The spell will not be removed from their spellbook once the permission is removed either, as you will have to cast a [`ForgetSpell`](ForgetSpell) on them instead. If all of your spells are granted this way, and none are taught, you can make the player forget all spells (`*`). |
| `magicspells.grant.*` | `false` | Gives the above permission for all spells. |
| <a id=tempgrant></a> |  |  |
| `magicspells.tempgrant.`+[`(permission-name)`](#spell-permission-name) | `false` | This permission is similar to the `grant` permission, however, the player's spell book does not need to be reloaded, nor do you need to make the player forget the spell, as the player is considered to own the spell while they have this permission for it. |
| `magicspells.tempgrant.*` | `false` | Gives the above permission for all spells. |
| <a id=learn></a> |  |  |
| `magicspells.learn.`+[`(permission-name)`](#spell-permission-name) | [Spell Default](#spell-default) | Players with this permission are allowed to learn the associated spells. |
| `magicspells.learn.*` | [Spell Default](#spell-default) | Gives the above permission for all spells. |
| <a id=cast></a> |  |  |
| `magicspells.cast.`+[`(permission-name)`](#spell-permission-name) | [Spell Default](#spell-default) | Players with this permission are allowed to cast the associated spells. |
| `magicspells.cast.*` | [Spell Default](#spell-default) | Gives the above permission for all spells. |
| <a id=teach></a> |  |  |
| `magicspells.teach.`+[`(permission-name)`](#spell-permission-name) | [Spell Default](#spell-default) | Players with this permission are allowed to teach the associated spells to other players. They will need to learn a [`TeachSpell`](TeachSpell) in order to utilise it. |
| `magicspells.teach.*` | [Spell Default](#spell-default) | Gives the above permission for all spells. |


## Spell Permission Name:

Refers to a spell's `permission-name`, which defaults to the spell's internal name. Multiple spells can have the same `permission-name`, meaning one permission could control multiple spells.


## Spell Default:

Default permission value depends on `default-all-perms-false` in `general.yml` being `false`, which it is by default. This means that by default, all players are given said permission. You can optionally turn toggle that option off if you want to give out that permission for specific spells, but in most servers you don't need to change this.



---
<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2><i>Magic without writing Java</i></h2>
    <h6><i>This is just some padding so that the header linking experience is better.</i></h6>
    <br>
    <img src="https://files.jasperlorelai.eu/magicspells/images/readme_icon.png" alt="MagicSpells Icon">
    <hr>
</div>
