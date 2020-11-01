[Link to a detailed guide.](http://magicspells.site.nfoservers.com/forums/discussion/29/conversation-spell)

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| conversation | Section of the spell. | null |

Example:
````yaml
variables:
    varMagicUserResponse:
        type: playerstring
conversation:
    spell-class: ".targeted.ConversationSpell"
    conversation:
        prefix: "&6[&fChat&6]"
        local-echo: true
        first-prompt:
            prompt-type: fixed-set
            prompt-text:  "Are you a magic user? Can you help me?"
            options:
                - "yes"
                - "no"
            variable-name: varMagicUserResponse
        timeout-seconds: 6
        escape-sequence: "No, sorry."
````