# Description:

These options extend from the [[Instant Spell]].

# Configuration:

| Option | Description | Variable Type | Default Value |
|--------|-------------|---------------|---------------|
| `always-activate` | Defines if the spell's reagents will be charged and the cooldown activated even if the spell fails to find a valid target. | Boolean | false |
| `play-fizzle-sound` | Defines if the spell should play the fire extinguished sound if the spell fails to find a valid target. | Boolean | false |
| `target-self` | Forces the targeting handler to target the caster instead. | Boolean | false |
| `spell-on-fail` | [Sub-spell](Spell-chaining#sub-spells) to cast if the spell fails to cast (e.g. if it fails to find a target). | String |  |
| `str-cast-target` | String to send to the target if the target is a player. | String |  |
| `str-no-target` | String to send to the caster if the target handler fails to find a valid target. | String |  |
