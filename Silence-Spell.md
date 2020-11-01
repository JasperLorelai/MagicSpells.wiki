# Silence Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/SilenceSpell.java)

**Description:** Targeted spell that takes away the target's ability to cast spells.

# Configuration:
| **Option** | **Description** | **Variable Type** | **Default Value** |
| ---------- | --------------- | ----------------- | ----------------- |
| `prevent-cast` | Whether to stop the target from casting spells. | Boolean | `true` |
| `prevent-chat` | Whether to stop the target from using chat. | allowed-spell-tags | `false` |
| `prevent-commands` | Whether to stop the target from using commands. | allowed-spell-tags | `false` |
| `spell-on-denied-cast` | Spell to cast whenever the target's spell was silenced. | String | null |
| `spell-on-denied-chat` | Spell to cast whenever the target's chat was silenced. | String | null |
| `spell-on-denied-command` | Spell to cast whenever the target's command was silenced. | String | null |
| `duration` | How long, in ticks, the silence spell lasts. | Integer | `200` |
| `allowed-spells` | A list of spells allowed to be used while silenced. | String List | null |
| `disallowed-spells` | A list of blacklisted spells that this silence specifically blocks. | String List | null |
| `allowed-spell-tags` | Any spell with a tag will be able to be used if that tag is placed in this list. For more information about tags go to [the spell configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#instant-spell-configuration) and scroll up a bit. | String List | null |
| `disallowed-spell-tags` | Any spell with a tag will not be able to be used if that tag is placed in this list. For more information about tags go to [the spell configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Spell-Configuration) and scroll all the way down to the `tags` description. | String List | null |
| `str-silenced` | String message sent to any player who is silenced. | String | "You are silenced! |

### Example:
````yaml
Silence:
    spell-class: ".targeted.SilenceSpell"
    range: 12
    prevent-cast: true
    prevent-chat: false
    prevent-commands: false
    duration: 30
    cooldown: 16
    allowed-spells:
        - list
        - help
    cost:
        - mana 35
    str-cost: 35 mana
    str-no-target: No target.
    str-cast-self: "You silence %t."
    str-cast-target: "%a silences you."
    str-silenced: "You are silenced."
````

