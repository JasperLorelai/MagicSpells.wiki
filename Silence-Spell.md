# Silence Spell
#### Targeted spell that takes away the target's ability to cast spells.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| prevent-cast | Whether to stop the target from casting spells. | true |
| prevent-chat | Whether to stop the target from using chat. | false |
| prevent-commands | Whether to stop the target from using commands. | false |
| duration | How long, in ticks, the silence spell lasts. | 200 |
| allowed-spells | A list of spells allowed to be used while silenced. | null |
| disallowed-spells | A list of blacklisted spells that this silence specifically blocks. | null |
| allowed-spell-tags | Any spell with a tag will be able to be used if that tag is placed in this list. For more information about tags go to [the spell configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#instant-spell-configuration) and scroll up a bit. | null |
| disallowed-spell-tags | Any spell with a tag will not be able to be used if that tag is placed in this list. For more information about tags go to [the spell configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#instant-spell-configuration) and scroll up a bit. | null |
| str-silenced | String message sent to any player who is silenced. | "You are silenced! |


Example:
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

