# Offhand Cooldown Spell

### Description:

Displays the cooldown of the configured spell on the item stack in the player's offhand slot.


**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| item  | The item placed in the slot and used to display the cooldown.  |  stone  |
| spell  | The spell to display the cooldown of.  |    |

**Example:**
````yaml
offhandcooldown:
  spell-class: ".OffhandCooldownSpell"
  item: stone
  spell: prayer
````