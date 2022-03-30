[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/ImpactRecordSpell.java)

# Impact Record Spell
While active, the spell saves the internal spell name of spells that the entity gets targeted by in a variable.

## Uses:
* Buff spell **Uses** increment whenever the entity is targeted.

## Configuration:
| Option | Description | Default Value |
|---|---|---|
| `variable-name` | Name of the variable | "" |
| `spells` | Spell list (filter) | null |
| `record-cancelled` | Whether the record should be cancelled | false |
