# Arrow Spell
### Warning!! This spell has been deprecated and merged with [bow spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/BowSpell) as of beta 5!

##### General spell. A spell that defines a bow when the arrow hits an entity or the ground it would cast a spell the bow-name is case sensitive.

**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| bow-name  | The name of the defined bow  |    |
| spell-on-hit-entity  | Spell to cast when the arrow hits an entity.  |    |
| spell-on-hit-ground  | Spell to cast when the arrow hits the ground.  |    |
| use-bow-force  | Whether to use the bow force as the strength of the spell.  |  true  |

**Example:**
````yaml
arrow:
  spell-class: ".ArrowSpell"
  bow-name: "Bow Of Destruction"
  spell-on-hit-entity: explode
  spell-on-hit-ground: explode
  use-bow-force: true
````