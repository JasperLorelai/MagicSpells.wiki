# Cleanse Spell
##### Targeted spell. Removes debuffs/buffs and Spells like buffs, stuns, dots, silences, levitates.

**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| remove  | list of [debuffs/buffs](https://minecraft.gamepedia.com/Status_effect) to remove. | "fire", "17", "19", "20" |

To remove spells use those prefixes:
  * `buff:buffSpellName`
  * `dot:dotSpellName`
  * `stun:stunSpellName`
  * `silence:silenceSpellName`
  * `levitate:levitateSpellName`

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
