# Bow Spell
##### General spell. A spell that defines a bow when the bow shoots a spell activates the bow-name is case sensitive.


**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| bow-name  | The name of the defined bow  |    |
| spell  | Spell to cast when the arrow is shot.  |    |
| use-bow-force  | Whether to use the bow force as the strength of the spell.  |  true  |

**Example:**
````yaml
bow:
    spell-class: ".BowSpell"
    bow-name: "Bow Of Volley"
    use-bow-force: true
    spell: volley
````