# SwitchSpell
**Targeted spell that switch you with your target.**
#### Configuration Options:
| Option | Description |Default Value|
| ---      | ---       |---|
|switch-back|Defines should caster swaps with target again after some time. Defines in ticks.|0|

#### Example:
```YAML
switchspell:
    spell-class: ".targeted.SwitchSpell"
    helper-spell: true
    switch-back: 0
```