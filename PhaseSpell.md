# **PhaseSpell**

### Description:

Targeted Spell. Phase through blocks.

### Configuration Options:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| max-distance | The maximum distance the caster can travel through solid matter to reach open air. This includes the distance leading up to the wall (the range).| 15 |
| range | The maximum distance the caster can be from the wall they are trying to phase through.| true | 
| allowed-pass-thru-blocks | A list of block type ids that can be phased through. If this option is empty or left out, all blocks can be phased through.| (empty) |
| str-cant-phase | The message that appears if the spell fails.| Unable to find a place to phase to. |

### Spell Default:

````yaml
Phase: 
    spell-class: ".instant.PhaseSpell"
    name: Phase
    cast-item: stick
    cooldown: 20
    allowed-pass-thru-blocks: []
    range: 5
    max-distance: 20
    str-cant-phase: Unable to find place to phase to.
````