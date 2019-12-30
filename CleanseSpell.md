# Cleanse Spell
##### Targeted spell. Removes debuffs/buffs and Spells like buffs, stuns, dots, silences, levitates.

**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| remove  | list of [debuffs/buffs](https://minecraft.gamepedia.com/Status_effect) to remove. | "fire", "hunger", "poison", "wither" |

To remove spells use those prefixes:
  * `buff:buffSpellName`
  * `dot:dotSpellName`
  * `stun:stunSpellName`
  * `silence:silenceSpellName`
  * `levitate:levitateSpellName`

If you want to remove all spells of a certain type use `*`:

`- buff:*` - this will cleanse all buff spells from the target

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
    - slowness
````
