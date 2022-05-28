# Conversation Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ConversationSpell.java)

## Description:
Opens a chat prompt that can be used to store the target's response in a variable.

## Configuration:

| Option | Description |
|---|---|
| `conversation` | Starts a section with a number of options. Will fail if not defined. |

### Conversation Options:
| Option | Description | Data Type |
|---|---|---|
| `prefix` | Accepts a string (**in quotes**), must be within the conversation section. | String |
| `local-echo` | Whether or not to let the player see their responses in chat. | Boolean (True/False) |
| `first-prompt` | Starts a section with a number of options. Will fail if not defined. | String |
| `timeout-seconds` | The amount of time until the conversation automatically closes. | Int |
| `escape-sequence` | The string (**in quotes**) the player can send to exit the conversation spell. | String |

### Prompt Options:

| Option | Description |
|---|---|
| `prompt-type` | Accepts the values regex, fixed-set, or enum. More info [here](https://github.com/TheComputerGeek2/MagicSpells/blob/3.6/MagicSpells%20Config%20Objects.md#conversationfactory). |
| `prompt-text` | Accepts a string. The message that will be sent to the player upon the spell being cast. |
| `variable-name` | The variable to save the response to. |

~~The conversation spell does not (currently) support regular color codes. However, you can use "§" to color code the messages.~~

The ConversationSpell now supports regular color codes. However, you can still use "§" to color code the messages.


## Example:
```yaml
variables:
    varMagicUserResponse:
        type: playerstring

Conversation:
    spell-class: ".targeted.ConversationSpell"
    target-self: true
    conversation:
        prefix: "§3§l[§bQuest§3§l] §7"
        local-echo: true
        first-prompt:
            prompt-type: fixed-set
            prompt-text: |
                Are you a magic user? Can you help me?
                §3Do you want to accept this quest? §bType your response!
                §7- §aYes
                §7- §cNo
            options:
                - "Yes"
                - "No"
            variable-name: varMagicUserResponse
        timeout-seconds: 6
        escape-sequence: "Exit"
```

Alternatively, here's a [link to a detailed guide.](http://magicspells.site.nfoservers.com/forums/discussion/29/conversation-spell)