# Action Bar Text
##### Shows a message on your action bar

#### Configuration:

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| message | Message on the action bar. | "" |
| broadcast | Should this message be broadcasted to all players? | false |

#### Example:
````yaml
actionbar:
    spell-class: ".instant.DummySpell"
    effects:
        eff1:
            position: caster
            effect: actionbartext
            message: "&6&lThis is a test message!"
            broadcast: false
````