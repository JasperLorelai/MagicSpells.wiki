Spell executes the specified commands. Can be specified to execute as the caster, targeted player, or as the console. Supports up to 10 custom parameters that can be used in commands.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/ExternalCommandSpell.java)

### Spell Options
| **Option**                   | **Description**                                                                                                                                            | **Default value**                       |
|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|
| can-cast-with-item           | Self-explanatory.                                                                                                                                          | true                                    |
| can-cast-by-command          | Self-explanatory.                                                                                                                                          | true                                    |
| command-to-execute           | List of commands to be executed. You leave out the first forward slash. Supports parameters specified [here](https://github.com/TheComputerGeek2/MagicSpells/wiki/External-Command-Spell#parameters).                                            |                                         |
| command-to-execute-later     | Works just like `command-to-execute` but the commands are executed after the delay specified in the `command-delay` option. For some reason, the `%var` and `%playervar` parameters don't work with this option. |                                         |
| command-delay                | The amount of delay in server ticks to execute the commands in `command-to-execute-later`.                                                                 | 0                                       |
| temporary-permissions        | A list of temporary permission nodes to grant for casting specific commands they won't have permissions to execute. Using `temporary-op` is easier though. |                                         |
| temporary-op                 | Self-explanatory. It's almost instant so you don't have to worry about players using commands they are not supposed to while they are opped.               | false                                   |
| require-player-target        | Self-explanatory.                                                                                                                                          | false                                   |
| block-chat-output            | Set to true to block chat output of specified commands.                                                                                                    | false                                   |
| str-blocked-output           | A custom string you can set to be sent to the player if `bloc-chat-output` is set to true.                                                                 ||
| execute-as-target-instead    | Executes specified commands as the targeted player if `require-player-target` is set to true.                                                              | false                                   |
| execute-on-console-instead   | Self explanatory.                                                                                                                                          | false                                   |
| str-cant-use-command         | String that gets sent when the player doesn't have permissions to execute specified commands.                                                              | &4You don't have permission to do that. |
| do-variable-replacement      | Lets you use `%var` and `%playervar` parameters in commands.                                                                                               | false                                   |
| use-target-variables-instead | If `do-variable-replacement` and `require-player-target` is set to true, it will parse targeted player's variable values for the `%var` parameter.         | false                                   |



### Parameters
The commands can use these parameters to fill in certain values inside them.

| **Parameter** 	| **Description** 	|
|----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| %a | Username of the caster. 	|
| %t | If `require-player-target` is true, it fills out the targeted player's username. 	|
| %1-%9 | Index parameters. Executing `/c extCmdSpell hi there` will replace %1 in the command with "hi" and %2 with "there". |
| %var:varName% | Requires `do-variable-replacement` set to true. Playerstring variables can only be parsed with this parameter. It fills the `varName` variable's value in the command. Add `:(int)` after the variable name to specify decimal spaces for other types of variables. Let's say `varName`'s value is at `10.51`. If not specified it will parse to "10.51". When set to 1 it will parse "10.5", if at 0 it will only parse "10". If both `require-player-target` and `use-target-variables-instead` is set to true, it will use targeted player's values.|
| %playervar:playerName:varName:0% | Requires `do-variable-replacement` set to true. Similar to the parameter above but it obviously does not support global variables (or playerstring as mentioned above). You can use the last two options on the ExternalCommandSpell to achieve this with the targeted player's username. |
| %arg:(index):defaultValue% | |



### Example
```yaml
console:
    spell-class: ".ExternalCommandSpell"
    execute-on-console-instead: true
    command-to-execute: ["say %a casted an External Command spell!"]
```
```yaml
version:
    spell-class: ".ExternalCommandSpell"
    temporary-op: true
    command-to-execute: [version MagicSpells]
    command-delay: 20
    command-to-execute-later: [version Effectlib]
```
```yaml
maxhp:
    # Set max health to a value with:
    # /c maxhp (number)
    spell-class: ".ExternalCommandSpell"
    temporary-op: true
    command-to-execute: ["ms variable modify meta_max_health %a =%1"]
```
```yml
tpToBed:
    spell-class: ".ExternalCommandSpell"
    incantations: ["/home bed"]
    temporary-op: true
    do-variable-replacement: true
    command-to-execute: ["minecraft:teleport %a %var:meta_bed_location_x:0% %var:meta_bed_location_y:0% %var:meta_bed_location_z:0%"]
    str-cast-self: "Teleported to bed location. If nothind happend, your bed location is not set and you should see an error in console."
```