# Broadcast
##### Broadcasts a message

#### Configuration:

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| message | Message to be broadcasted. | "" |
| range | Range of the broadcast. (0 is global) | 0 |
| targeted | Should it broadcast the message to the target? | false |

#### Example:
````yaml
broadcast:
    spell-class: ".instant.DummySpell"
    effects:
        eff1:
            position: caster
            effect: broadcast
            message: "&bTest Broadcast!"
            range: 25
````