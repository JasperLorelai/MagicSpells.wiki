# SwitchSpell
**Targeted spell that switches you with your target.**
#### Configuration Options:
| Option | Description |Default Value|
| ---      | ---       |---|
|switch-back|Defines should caster swaps back with target after some time. Defines in ticks.|0|

#### Example:
```YAML
switchspell:
    spell-class: ".targeted.SwitchSpell"
    helper-spell: true
    switch-back: 0
```