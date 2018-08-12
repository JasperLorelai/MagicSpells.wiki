Passive Spell. Activates spells depending on the trigger type.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| triggers | A list of triggers that activate this spells' effects. List of triggers below. | null |
| chance | The chance that this spell will activate when the trigger occurs. Should be a number between 1 and 100 | 100|  
| cast-without-target | If you use targeted spells but the trigger does not have a target, they will normally not be casted. If you would like them to cast anyway, set this option to true. Note that the External Command Spell is considered a targeted spell. | false |
| send-failure-messages | Whether to send failure messages, like "on cooldown" and "missing reagents." | false |
| delay | The number of ticks to delay spell activation after the trigger is detected. A value of -1 means that the spells will activate at the same time as the trigger (often means just before), a value of 0 means the spells will activate immediately after the trigger, and any value greater than 0 is the number of ticks to wait before activating the spells. | -1 |
| cancel-default-action | Whether to cancel the default action that was triggered. For example, with a damage-based trigger, setting this to true would cancel the damage. This will not work if there is any delay (the delay must be -1 for it to work). | false |
| cancel-default-action-when-cast-fails | An addition to the cancel-default-action field. Also cancels the default action when the trigger tried casting the spell but the spell was unsuccessful. | false |
| ignore-cancelled | Don't cast if the event HAS been cancelled | true |
| require-cancelled-event | Don't cast if the event HASN'T been cancelled | true |
| send-failure-messages | Will send messages upon spell activation failure | false |
| spells | A list of spells to activate when this spell is triggered. | null |

**Triggers**

Triggers are specified in the format: <name> [var]. Not all triggers use a variable, but some do.  

**Damage Based Triggers**

| Option | Description |  
| ------------- | ------------- |  
| takedamage | Triggers when the player takes damage. The var is the item (or comma-separated list) that the attacker is holding, or a damage type (or comma-separated list). Leave out the var to allow any damage source. |
| givedamage | Triggers when the player gives damage. The var is the item (or comma-separated list) that the player is holding. Leave out the var to allow any item. |
| kill | Triggers when the player kills an enemy. The var is the type of entity (or comma-separated list) killed. Leave out the var to allow any entity. |
| death | Triggers when the player dies. Note that this may cause odd behavior in some situations, since dead players can't really cast spells. |