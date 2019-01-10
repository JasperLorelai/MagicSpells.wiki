# Cleanse Spell
##### Targeted spell. Removes debuffs/buffs and BuffSpells.


**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| target-players  | Whether to target players or not.  |  true  |
| target-non-players  | Whether to target nonplayers or not.  |  false  |
| remove  | ***list*** of [debuffs/buffs](https://minecraft.gamepedia.com/Status_effect) to remove(Use "buff:{internalname}" to remove BuffSpells).  |  "fire", "17", "19", "20"  |

**Example:**
````yaml
cleanse:
  spell-class: ".targeted.CleanseSpell"
  name: cleanse
  cast-item: stick
  cooldown: 10
  target-self: true
  remove:
    - fire
    - 2
````
