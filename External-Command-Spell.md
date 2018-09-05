# External Command Spell
##### A spell that is used to run commands. This spell can target entities, Run commands as the player and also run commands through the console


**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| can-cast-with-item | Whether the spell can be bound/cast to/with an item or not | true  |
| can-cast-by-command | Whether the spell can be cast through a command or not  | true  |
| command-to-execute  | The command that is run when the spell is cast | null (requires input) |
| command-to-execute-later | The secondary, tertiary etc commands that will be executed later | null (requires input) |
| command-delay | The delay between commands executed (command-to-execute-later must have an input | 0 |
| command-to-block | A list of commands to block the player from using, it is advised however that the option temporary-permissions is used instead | null(requires input) |
| temporary-permissions | The permissions given to a person for the use of the spell, when the spell is no longer in 'affect' the permissions will dissapear, it is advised that ****luckperms**** are used with this option and although ****permissionsEX**** could work, it isn't advisory to try| null (requires input) |
| temporary-op | This grants the user operator permissions (OP) whilst the command is being executed, when the command finishes executing, the operator is taken away | false |
| require-entity-target | This option changes the castability of the spell, if there is no target, the spell, this option is required to be true in order to target a person | false |
| block-chat-output | In an instance where the command returns a message to the caster that you don't want them to see, this option needs to be checked to true | false |
| execute-as-target-instead | If this option is set as true, the target will execute the command instead of the cast or the console | false |
| execute-on-console-instead | If this option is set as true, the command will be run by the console, ****%a**** will still work | false  |
| str-cant-use-command | The message returned if the command executor does not have the required permissions to run the command | &4You don't have permission to do that. |

**Example:**
````yaml
````

*W.I.P: libnexus#7075*