# Confusion Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/instant/ConfusionSpell.java)

##### Instant spell. Causes nearby monsters to attack each other.


**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| radius | The radius of the spell. | 10 |

**Example:**
````yaml
confusion:
  spell-class: ".instant.ConfusionSpell"
  description: Cause nearby monsters to attack each other.
  cast-item: stick
  cooldown: 20
  radius: 10
  cost:
      - mana 30
  str-cost: 30 mana
  str-cast-self: You cause nearby monsters to become confused and attack each other.
````