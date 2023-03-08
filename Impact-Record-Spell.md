# Impact Record Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/ImpactRecordSpell.java)

## Targeting:
This spell can be casted by/on all living entities.

## Description:
While active, the spell saves the internal spell name of spells that the entity gets targeted by in a variable.

## Uses:
Buff spell **Uses** increment whenever the entity is targeted.

## Configuration:
| Option | Description | Default Value |
|---|---|---|
| `variable-name` | Name of the variable | "" |
| `spells` | A list of spells to record. If left blank, this will record all spells. | null |
| `denied-spells` | A list of spells to exclude from recording. | null |
| `spell-tags` | Any spell with a tag in this list will be affected by this spell. For more information about tags, check [the general configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration) | null |
| `denied-spell-tags` | Any spell with a tag in this list will not be affected by this spell. For more information about tags, check [the general configuration page](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration) | null |
| `record-cancelled` | Whether the record should be cancelled | false |
